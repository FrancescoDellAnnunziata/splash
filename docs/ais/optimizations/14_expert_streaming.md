# 14 — Esperti in streaming e memoria

**Ripresa del 29 dicembre** · Concordare runner e protocollo E-14-9 (`R-20261229-14-cache`) secondo [D-026](../DECISIONI.md). Valutare il beneficio in decode. Diagnostica L0 solo se serve per decidere il passo successivo.

| Voce | Valore |
| --- | --- |
| Stato | 🔵 In analisi |
| Priorità · Fase | P0 · 0–1 |
| Livello di correttezza | L0 per memoria e letture; L2 se si cambia quantizzazione |
| Dipende da | Fase 0 |
| Riferimenti verificati | Splash `9b9c018a`, AIS `2bdad83cf` |

Aggiunta il 28 dicembre 2026 dopo il confronto con l'inventario completo di AIS ([COPERTURA_AIS.md](../COPERTURA_AIS.md)). Priorità e fase confermate dall’utente (D-018). Etichette, soglie e gradini: [manuale](../AIS_SPLASH_OPERATIVITA.md).

## Obiettivo

Fare in modo che gli esperti necessari siano già in RAM, così che decode e prefill non aspettino l'SSD.

## Perché conta su questo Mac

- Qwen4-35B-A3B UD-Q4_K_M ha 19.233 MiB di esperti e 3.336 MiB di altri pesi residenti [UPSTREAM, `docs/validate.md`]: 22,0 GiB **prima** di draft, KV, stati, arene e macOS [CALCOLO]. Su 32 GiB può starci quasi tutto oppure no: [MISURA-SPLASH] store parziale nella configurazione scelta, `R-20261228-14-esperti`.
- Un Mac da 24 GB tiene metà degli esperti e scrive più lentamente di uno da 36 GB in su [UPSTREAM, `docs/performance.md`].
- Su quel Mac **ogni GiB in più di esperti accelera il decode dell'11–23%** [UPSTREAM, `docs/server.md`].
- Un GiB contiene circa 545 esperti su 10.240, il 5,3%. Un token ne usa 320, circa 600 MiB: alla velocità di lettura misurata da AIS, ogni 10% di esperti mancanti costa circa 32 ms per riga elaborata, senza letture anticipate [CALCOLO].

**Conseguenza per tutte le schede**: se gli esperti non stanno tutti in RAM, la memoria spesa altrove si paga in velocità e quella risparmiata si guadagna. Lane tenute, checkpoint e buffer vanno giudicati anche così.

## In AIS [STORICO-AIS]

Prove su Qwen3.8-Flash-Next 180B, stessa famiglia di Qwen4, su questo M4 da 32 GiB: lì lo streaming domina, quindi le percentuali **non si trasferiscono**.

| Prova | Esito |
| --- | --- |
| Lettori SSD | Quattro saturano a circa 1,8–1,9 GiB/s; otto e sedici non aggiungono nulla |
| Gruppi di prefill da 8.192 token invece di 2.048 | 48% di tempo in meno su un documento da 8K |
| Lettura diretta degli esperti nei buffer | Primo token 49–55% più rapido |
| Cache esplicita da 2 GiB | Regressiva |
| Cache esplicita da 16 GiB | Chat −21%, tool call −24%; con gruppi da 8.192 esaurisce la memoria Metal |
| Eliminazione degli esperti deboli | Al massimo 1,04 volte più veloce: chiusa |

## In Splash oggi [CODICE]

Tutte le leve AIS riuscite esistono già, in forma più evoluta.

| Bisogno | Già presente | Dove |
| --- | --- | --- |
| Letture dirette, senza cache del sistema | `F_NOCACHE`, 32 lettori | `runtime/model/SsdReaders.hpp:22` (`kSsdReaders`) |
| Gruppi grandi | Quattro blocchi da 2.048 righe, strato per strato: ogni esperto si legge una volta | `runtime/model/RuntimeArenas.hpp:37` (`kPrefillGroupChunks`) |
| Lettura anticipata | Esperti probabili dello strato successivo | `runtime/model/ExpertStore.cpp:39` (`kAheadReaders`) |
| Scelta di chi resta | Sostituzione adattiva: il decode protegge i propri esperti dai prompt lunghi | `runtime/model/ExpertStore.cpp` |
| Riempimento a riposo | Legge gli esperti assenti quando non ci sono richieste | `runtime/model/ExpertStore.hpp:65` (`fillFree`) |
| Seconda possibilità in RAM | `--expert-file-cache on`, spento di serie | `docs/server.md` |
| Diagnosi | `streamed_experts`: `experts`, `slots`, `resident`, letture per uso | `docs/api.md` |

Non manca quindi un meccanismo: manca sapere **quale ripartizione della memoria conviene su un M4 da 32 GiB**. Upstream documenta 16, 24 e 36 GB o più, non questa taglia.

## Varianti, in ordine

| Variante | Idea | Codice | Rischio |
| --- | --- | --- | --- |
| EXP-0 | Misura: esperti residenti, letture e attese per token a due o tre valori di `--expert-memory` | Nessuno | Basso, sotto guardiano |
| EXP-A | Configurazione consigliata: `--max-memory`, `--max-context`, `--kv-format nvfp4`, `--expert-file-cache on`, uno alla volta | Nessuno | Basso; NVFP4 è L2 |
| EXP-B | Quantizzazione più leggera degli esperti, per tenerli tutti in RAM | Nessuno | L2; richiede un download e una prova di qualità, quindi un'autorizzazione |
| EXP-C | Migliorare previsione o ordine delle letture | `runtime/model/ExpertStore.cpp` | Alto: solo se EXP-0 mostra attese ancora ampie dopo EXP-A |

## Invarianti e DFlash2

- Gli output non dipendono da dove sta un esperto: residente o letto, bit identici per costruzione [UPSTREAM]. Con `--verify-rows auto` può però cambiare il numero di righe verificate, quindi l'arrotondamento: per confrontare i token si usa `all`.
- Ogni riga verificata in più può richiedere altri esperti. Il numero di righe conveniente cambia con la quota residente: pannello della scheda [10](10_dflash2.md) a ogni valore di `<E>`.
- `--expert-memory` con un valore fisso non cresce e non cede memoria: giusto per confrontare, non necessariamente per l'uso quotidiano.

## Generalizzazione

Vale per ogni MoE in streaming. La regola va espressa in quota di esperti residenti e velocità dell'SSD, non in GiB né per nome di modello.

## Misure

- **Workload**: W01, W10, W08; W14 a 8K e 32K; W15 per la pressione.
- **Metriche primarie**: millisecondi per token a regime; TTFT a 8K; quota `resident` su `experts`.
- **Contatori**: `streamed_experts`, `disk.weights_read_bytes`, `memory_plan.budget`, swap.
- **Attenzione**: dopo l'avvio lo store si riempie a riposo. Si misura a store stabile e, separatamente, appena avviato.

## Accettazione e abbandono

- **G0**: attese per esperti ≥ 10% del ciclo di decode o del TTFT.
- **Accettazione**: millisecondi per token −10% a parità di output, swap nullo, nessuna regressione oltre il 3% sugli altri workload.
- **Abbandono**: al valore di `<M>` scelto tutti gli esperti restano residenti: si chiude come già coperta e il collo di bottiglia è la GPU.

## Rischi

| Rischio | Contromisura |
| --- | --- |
| Un budget alto porta swap o pressione | Salita per gradi, arresto del guardiano al primo evento |
| La cache del sistema falsa il confronto | Stesso stato di partenza nei quattro giri; `--expert-file-cache` è una variante, non un default |
| Scegliere su prompt brevi | Decisione solo dopo W14 e W08 |

**Rollback**: opzioni del server per EXP-0, EXP-A ed EXP-B; revert per EXP-C.

## Esperimenti

| ID | Scopo | Stato | Rapporto |
| --- | --- | --- | --- |
| E-14-0 | EXP-0 | Diagnostico, costo isolato non misurato | `R-20261228-14-esperti` |
| E-14-1 | Analisi offline | G0 inconcludente, prova minima proposta | `R-20261229-14-attese` |
| E-14-2 | Fattibilità della traccia | Preparazione chiusa | `R-20261229-14-traccia` |
| E-14-3 | Traccia sintetica | Diagnostico parziale | `R-20261229-14-collaudo` |
| E-14-4 | Letture concorrenti | Invalido, sincronizzazione da correggere | `R-20261229-14-descrittori` |
| E-14-5 | Acquisizione sincronizzata | Riuscita sul sintetico, G0 aperto | `R-20261229-14-sincronizzazione` |
| E-14-6 | Pilota W01 | Inconcludente, CPU estranea prima della prima richiesta | `R-20261229-14-pilota` |
| E-14-7 | Pilota con pausa | Inconcludente, nessuna attribuzione esclusiva | `R-20261229-14-pause` |
| E-14-8 | Progetto offline | Confronto proposto, nessuna misura | `R-20261229-14-progetto` |
| E-14-9 | Cache native off/on | Runner verificato staticamente, adattamento e campagna da concordare | `R-20261229-14-cache` |
