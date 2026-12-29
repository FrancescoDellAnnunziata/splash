# 10 — Integrazione e ottimizzazione di DFlash2

| Voce | Valore |
| --- | --- |
| Stato | 🔵 In analisi |
| Priorità · Fase | P0 · 3, ma le sue prove valgono da subito per tutte le schede |
| Livello di correttezza | L0 sui token greedy in `P-RIP` |
| Dipende da | Fase 0 |
| Riferimenti verificati | Splash `9b9c018a`, AIS `2bdad83cf` |

Etichette, soglie e gradini: [manuale](../AIS_SPLASH_OPERATIVITA.md). Invarianti del draft: manuale §12.

## Obiettivo

1. Dare a ogni altra scheda una prova certa di non aver danneggiato il draft.
2. Verificare che le scelte speculative di Splash, tarate per lo più su altri chip e modelli, siano giuste su M4 con Qwen4.

## In AIS [STORICO-AIS]

AIS non usa DFlash2 ma MTP e n-gram. Dati utili solo come avvertimento:

- MTP su Qwen4: 40,6 token/s su JSON prevedibile, con TTFT peggiore;
- 2 o 3 token MTP sul 9B: TPOT +22% e +60%;
- n-gram: −26% di TPOT su testo copiato, −11…−42% nella riscrittura;
- output agentico: tetto stimato del 3,7–7,6%.

Lezione: **l'accettazione dipende dal tipo di testo più che dal modello**, e un guadagno su JSON non dice nulla sul resto.

## In Splash oggi [CODICE]

| Decisione | Meccanismo | Dove |
| --- | --- | --- |
| Che cosa proporre | Grammatica forzata, poi lookup, poi draft; il lookup si unisce all'albero | `runtime/model/Runtime.cpp:2488` (`proposeChain`) |
| Se saltare il draft | Copia con probabilità ≥ 0,9 | `LookupAcceptance::kSure` |
| Quanto crede il motore a una riga | Regressione logistica, riadattata ogni 64 cicli su 4.096 etichette, distinta fra greedy e campionamento | `runtime/model/VerifyBudget.hpp` |
| Quante righe verificare | Token attesi per costo misurato | `runtime/model/Runtime.cpp:2618` (`chooseStep`), `runtime/model/StepCosts.hpp` |
| Quando calcolare il draft | In coda al comando precedente, per nascondere la latenza | `runtime/model/Runtime.cpp:2423` (`encodeDraftAhead`) |

Le stime iniziali del modello di accettazione sono state adattate su Qwen3.8-Flash-Next e Qwen3.6-35B-A3B [UPSTREAM]; poi si correggono in servizio. Su M4 una matrice di 16 righe del draft costa 1,7 volte quella da 8 [UPSTREAM]; Qwen4 usa 8 righe.

## Dove può restare un margine

| Domanda | Perché su questo Mac | Segnale |
| --- | --- | --- |
| L'avvio usa stime lontane dal vero? | Priori di altri modelli, sessioni brevi | Accettati per ciclo nei primi 64 cicli contro i successivi |
| Il costo per riga è stimato bene con esperti in streaming? | Ogni riga può richiedere letture da SSD | Profilo per ciclo, CostLine non espone `step_residual_ms` |
| Le righe scelte sono troppe o poche? | GPU piccola | `P-DEF` contro `--verify-rows all` |
| Il draft anticipato viene spesso buttato? | Cancellazioni, tool call brevi | Conteggio, se la misura lo richiede |
| La ripresa riduce l'accettazione? | Finestra ricostruita da codici | Primi 256 token dopo una ripresa |

[IPOTESI] La selezione automatica è vicina all'ottimo; il margine più probabile è nel costo degli esperti letti durante la verifica.

## Varianti, in ordine

| Variante | Idea | Rischio |
| --- | --- | --- |
| DF-0 | **Pannello di regressione**: W02, W07, W09, W10 con proposti, accettati, righe e tempo per ciclo | Nessuno |
| DF-A | Confronto fra scelta automatica e profondità fisse, solo come misura | Nessuno |
| DF-B | Priori migliori per Qwen4, se DF-0 mostra un avvio lento | Medio: devono valere per più modelli |
| DF-C | Costo delle letture degli esperti nel modello di costo, se i profili appaiati lo giustificano | Alto |

DF-B e DF-C toccano regole generali di Splash: «prima una regola fissa, poi uno stimatore, solo con A/B».

## Pannello di regressione

Ogni scheda che modifica stato, KV, prefill o decode allega questa tabella al rapporto.

| Workload | Token/ciclo A | B | Accettati/proposti A | B | ms/token A | B | Token uguali in `P-RIP` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| W02, dopo una ripresa | | | | | | | |
| W07, copia | | | | | | | |
| W09, JSON | | | | | | | |
| W10, imprevedibile | | | | | | | |

Cautele: con `--verify-rows auto` e un MoE in streaming i token possono variare fra due esecuzioni anche senza modifiche; W10 usa campionamento, quindi si confrontano medie su più semi.

## Generalizzazione

DF-0 vale per ogni modello con draft. Qualunque nuova stima iniziale si verifica su almeno un altro modello.

## Accettazione e abbandono

- **DF-0**: ripetibile, rumore ≤ 5%.
- **DF-B, DF-C**: miglioramento netto end-to-end ≥ 10% sul workload dichiarato, nessun altro peggiora oltre il 3%, token invariati in `P-RIP`.
- **Abbandono**: la scelta automatica sta entro il 3% dalla migliore profondità fissa su ogni workload → 🔴 «già coperta».

## Rischi

| Rischio | Contromisura |
| --- | --- |
| Ottimizzare per il benchmark | Prompt di taratura distinti da quelli di accettazione |
| Priori specifiche di un modello | Prova su una seconda famiglia |
| Accettazione alta ma tempo peggiore | Il verdetto è sempre sul tempo |

**Rollback**: revert; nessun formato cambia.

## Esperimenti

[MISURA-SPLASH] `R-20261228-00-correttezza` • Contatori di proposta e accettazione disponibili per W07, W09 e W10. Costo per riga non misurato.

| ID | Scopo | Stato | Rapporto |
| --- | --- | --- | --- |
| E-10-0 | DF-0 su Splash non modificato | Separati batch e cicli con proposte, CostLine in streaming. Misura da eseguire | `R-20261229-10-cicli` |
| E-10-1 | DF-A | Da eseguire, Fase 3 | — |
