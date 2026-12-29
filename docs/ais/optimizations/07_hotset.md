# 07 — Hotset durante la generazione

| Voce | Valore |
| --- | --- |
| Stato | 🔵 In analisi |
| Priorità · Fase | P2 · 4 |
| Livello di correttezza | L2; L0 per la sola cache dei blocchi |
| Dipende da | 04 |
| Riferimenti verificati | Splash `9b9c018a`, AIS `2bdad83cf` |

Etichette, soglie e gradini: [manuale](../AIS_SPLASH_OPERATIVITA.md).

## Obiettivo

Durante il decode a contesto lungo, leggere meno memoria a ogni passo senza perdere accesso al resto della conversazione.

## In AIS [STORICO-AIS]

- `DecodeWorksetState` (`AIS:ais/src/ais_snapkv.hpp:232`): una maschera reversibile con testa, coda e blocchi che coprono il 90–95% della relevance; nessuna cella eliminata. Si allarga quando la fase del testo lo richiede.
- TPOT a 8K / 24K: denso −18% / −41%; iSWA −10% / −3%.
- **Correzione.** I valori pubblicati per M-RoPE (−9% / −9%) e ibrido (+4% / −10%) non valgono: un audit AIS del novembre 2026 ha trovato che su quei modelli la maschera era inerte, quindi si misurava la KV piena.
- Resa attiva, su 104 domande a 8K la maschera ha **perso** 7,7 punti sull'ibrido da 9B (92 contro 100) e 51 su Qwen2.5-VL, senza alcun guadagno di tempo. Non è stata promossa.
- **Su Qwen4 l'hotset non è mai stato davvero provato.** Le prove si fermano a circa 1.600 token (6,331 contro 6,332 s) e il codice attuale lo ignora: la selezione QSA sostituisce la maschera su cui agisce (`AIS:src/models/qwen4exp.cpp:986` (`build_attn_qsa`)) e la maschera dei blocchi non lo consulta. Il log lo dichiara attivo anche quando non ha effetto. Non è quindi un esito negativo: è un esito mancante.

## In Splash oggi [CODICE]

**Hotset e QSA sono meccanismi diversi.** Precisazione del 28 dicembre 2026, su osservazione dell'utente: la prima stesura li trattava come equivalenti.

| | Hotset AIS | QSA |
| --- | --- | --- |
| Origine | Politica del motore, esterna al modello | Parte del modello, addestrata con lui |
| Segnale | Attenzione effettiva misurata nel prefill | Punteggio di un indice dedicato |
| Quando sceglie | All'inizio della risposta; poi cambia solo con la fase del testo | A ogni token, per ogni riga |
| Ambito | Un solo insieme per tutti gli strati | Un insieme diverso per ogni strato ad attenzione piena |
| Quantità | Il 90% della relevance, almeno un quarto del contesto | 512 blocchi, 2.048 token, sempre |
| Span protette | Sì: può garantire che un file resti visibile | No: decide solo il punteggio |
| Effetto sugli output | Li approssima | Nessuno: è il modello |

**Si sovrappongono in un punto solo**: quanta KV si legge a ogni passo. Lì la QSA è già più stretta, perché oltre 8.192 token un quarto del contesto supera i suoi 2.048 [CALCOLO]: aggiungere l'hotset per leggere meno KV non serve.

Restano tre usi che la QSA **non** copre: ridurre i candidati a cui dare un punteggio (HOT-B), decidere che cosa tenere in RAM (HOT-C), garantire le span protette. Il terzo cambierebbe ciò che il modello si aspetta di leggere: si considera solo se la suite 09 mostra copie sbagliate dovute alla selezione.

Ciò che ancora cresce con il contesto:

| Costo | Crescita | Stima a 128K token |
| --- | --- | --- |
| Punteggio di **tutti** i blocchi, per riga e strato | Lineare | 80 MiB letti per passo [CALCOLO] |
| Selezione radix su tutti i punteggi | Lineare | Non misurato |
| Unione dei blocchi di quattro righe | Lenta | Da 1,2 a 2,3 volte i 512 [UPSTREAM] |
| Blocchi della KV su SSD | Con la quota versata | Già mitigato da `KvBlockCache` |

`KvBlockCache` (`runtime/model/KvBlockCache.hpp`), regolata con `--sparse-kv-memory`, è un hotset **di archiviazione**: tiene in RAM i blocchi letti di recente di richieste la cui KV è su SSD. Non cambia gli output.

## Rinvio al margine

[CALCOLO] A circa 110 GB/s di banda, il valore che Splash assume per un M4 con 10 core, leggere 80 MiB costa circa 0,8 ms per passo a 128K, e un quarto a 32K. Un passo di verifica su questo Mac dura presumibilmente decine di millisecondi [IPOTESI]. **Il margine è quindi probabilmente sotto il 5% per i contesti usati**: E-04-0 lo conferma o lo smentisce prima di qualunque progetto.

## Varianti, in ordine

| Variante | Idea | Rischio |
| --- | --- | --- |
| HOT-0 | Misura: quota di punteggio e selezione nel passo, da 8K a 128K | Nessuno |
| HOT-A | Verificare se la dimensione automatica di `KvBlockCache` è giusta quando la KV è su SSD | Basso: L0 |
| HOT-B | Preselezione: dare un punteggio solo ai blocchi scelti di recente, alla coda e ai nuovi, con una rivalutazione completa ogni M passi. In alternativa i candidati vengono dall'hotset di inizio risposta, con le span protette | Alto: L2 |
| HOT-C | **Hotset di residenza**: la relevance decide quali blocchi della KV restano in RAM e quali vanno su SSD; la QSA continua a scegliere fra tutti | Medio: L0, un blocco mancante si legge da SSD |

HOT-C usa l'idea AIS senza approssimare nulla. Splash versa già la KV su SSD con output identici bit per bit [UPSTREAM], ma tiene i blocchi letti **di recente**; l'hotset sceglierebbe quelli **rilevanti** già prima del primo token. La RAM liberata andrebbe agli esperti, scheda [14](14_expert_streaming.md). Il limite è la dimensione: a 128K la KV INT8 vale 1.380 MiB e la cache minima dei blocchi 585 [UPSTREAM], quindi al massimo circa 800 MiB; a 64K quasi nulla [CALCOLO]. Interessa solo i contesti molto lunghi.

HOT-B può sbagliare in un solo modo, ma grave: un blocco diventa rilevante fra due rivalutazioni. È lo stesso errore visto in AIS nelle copie da file vecchi. Regola minima: rivalutazione completa all'inizio di ogni turno, all'apertura di una tool call, all'inizio di un blocco di codice, e disattivazione durante il lookup.

## Invarianti e DFlash2

- Righe dell'albero e righe a catena devono selezionare gli stessi blocchi per lo stesso cammino: Splash oggi lo garantisce bit per bit.
- Mai saltare la sottomissione delle chiavi dei nuovi blocchi: l'indice resta completo.
- Una selezione diversa cambia i logits, quindi l'accettazione: si confronta il tempo totale.

## Generalizzazione

Qwen3.8-Flash-Next ha la stessa struttura. **Dove manca la QSA** l'hotset di AIS avrebbe il suo ruolo pieno, ma i precedenti vanno letti per tipo di modello:

| Famiglia in Splash | Classe AIS più vicina | Precedente |
| --- | --- | --- |
| Qwen3.6, Qwen3.8 (GDN più attenzione piena) | Ibrido da 9B | A 8K −7,7 punti e nessun guadagno; oltre, non misurato |
| Muse Glimmer, Flint (finestra scorrevole più strati globali) | iSWA | −10% a 8K, −3% a 24K |
| Densi ad attenzione piena | Densi | −18% a 8K, −41% a 24K: il caso migliore, ma nessuna famiglia supportata è di questo tipo |

Servirebbero REL-C e una maschera nei kernel a pagine: si valuta in Fase 7.

## Misure

- **Workload**: W11 e W14 a 32K, 64K, 128K con almeno 1.024 token generati; suite 09; W15 per HOT-A.
- **Metriche primarie**: millisecondi per token; profilo `block_indexer_score*` e `block_indexer_select*` separato; copie esatte da turni lontani.

## Accettazione e abbandono

- **G0**: punteggio e selezione ≥ 10% del tempo del passo a 64K.
- **Accettazione HOT-B**: decode −5% o più oltre 2 × rumore; suite 09 intatta; nessun fatto perso.
- **Accettazione HOT-C**: output identici; millisecondi per token −5% o più oltre 2 × rumore a 128K rispetto allo spill attuale.
- **Abbandono**: quota sotto G0 → HOT-B 🔴 per margine insufficiente; HOT-C si decide a parte, solo se si usano contesti oltre 64K.

**Rollback**: revert; nessun formato cambia.

## Esperimenti

| ID | Scopo | Stato | Rapporto |
| --- | --- | --- | --- |
| E-07-0 | HOT-0, insieme a E-04-0 | Distinti candidati e spill, W14 breve in uscita. Misura da eseguire | `R-20261229-07-hotset` |
