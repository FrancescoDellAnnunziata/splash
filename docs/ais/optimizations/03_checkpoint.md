# 03 — Checkpoint selettivi

| Voce | Valore |
| --- | --- |
| Stato | 🔵 In analisi |
| Priorità · Fase | P0 · 2 |
| Livello di correttezza | L1 |
| Dipende da | 02 (cause del ricalcolo) |
| Riferimenti verificati | Splash `9b9c018a`, AIS `2bdad83cf` |

Etichette, soglie e gradini: [manuale](../AIS_SPLASH_OPERATIVITA.md). Elenco degli stati già conservati: [architettura](../ARCHITETTURA.md) §4.

## Obiettivo

Avere uno stato ricorrente vicino al punto in cui il prossimo prompt divergerà, senza rallentare il primo turno né occupare memoria inutile.

## In AIS [STORICO-AIS]

- Checkpoint prima di ogni messaggio utente e vicino alla fine del prompt, con distanza minima di 8.192 token e tetto di 32 stati (`AIS:ais/src/ais_encode.hpp:112`).
- Qwen4-35B: 107,98 → 33,62 s a 7.582 token, una coppia, footprint +9,8%, oltre soglia. Stato serializzato di 63,1 MiB.
- Scartati N−28, N−512 e adattivo storico: rallentavano il primo turno o superavano la memoria.
- Checkpoint nella memoria del dispositivo: stessi output, −0,55…−0,75 GB.

## In Splash oggi [CODICE]

I costi sono diversi da AIS: lo stato in cache è in codici INT8 (parte ricorrente circa 15 MiB contro 60 [CALCOLO]) e si cattura sulla GPU.

| Regola | Dove |
| --- | --- |
| Intervallo di 4.096 token, nessuno entro 2.048 dalla ripresa o dal replay | `runtime/engine/Engine.hpp:70` (`plannedCheckpoints`) |
| Inserimento di un confine con finestra draft completa | `runtime/engine/Engine.cpp:1171` (`addStateBoundary`) |
| Pubblicazione e ritiro del precedente | `runtime/engine/Engine.cpp:1311` (`publishStateBoundary`) |
| Riserva prima della **prima** tool call | `runtime/engine/Engine.cpp:1637` (`followCall`) |
| Storia sparsa su SSD, ogni 8.192 token | `runtime/engine/Cache.hpp:578` (`kSparseHistoryTokens`) |

I checkpoint ogni 4.096 sono **usa e getta**: ognuno ritira il precedente, salvo le eccezioni. Una conversazione lunga in sola RAM conserva quindi pochi punti: testa, replay, risposta, alternativa. Un edit nel mezzo riparte dalla testa o dalla storia sparsa, se l'SSD l'ha scritta.

## Dove può restare un margine

1. **Edit nel mezzo** (W05) e rigenerazione di un turno lontano.
2. **Seconda e successive tool call** della stessa risposta: la riserva copre solo la prima.
3. **Confini su multipli fissi** invece che sull'inizio di un messaggio, dove le divergenze avvengono davvero.
4. **Prompt sotto 4K**: nessun checkpoint intermedio.

[IPOTESI] Spostare gli stessi stati sui confini di messaggio riduce i token ricalcolati a parità di memoria.

## Varianti, in ordine

| Variante | Idea | Interviene su | Rischio |
| --- | --- | --- | --- |
| CKPT-0 | Misura: distanza fra punto di divergenza e stato usato, in W04 e W05 | Nulla | Nessuno |
| CKPT-A | A parità di numero, arrotondare ogni checkpoint all'ultimo inizio di messaggio precedente | Il server comunica le posizioni, `runtime/engine/Protocol.hpp`; `plannedCheckpoints` | Medio |
| CKPT-B | Tenere lo stato dell'ultimo messaggio utente anche dopo il replay successivo | `runtime/engine/StateCache.cpp` | Medio: uno stato in più |
| CKPT-C | Spaziatura guidata dal riuso osservato | `runtime/engine/WriteBehind.cpp` | Alto: è uno stimatore, serve prima una regola fissa che perda |

Prima di CKPT-A si prova `--cache-history-spacing 4K`, che esiste già: se basta, la scheda si chiude con una raccomandazione d'uso.

## Invarianti e DFlash2

- Confine multiplo di 32 token, con finestra di `min(token, 2048)` righe catturate.
- Due confini più vicini di 2.048 token prolungano la stessa cattura (`planDraftContext`): non costano due finestre, ma allungano le righe catturate. Si misura.
- Un comando di prefill si interrompe ai confini di cattura (`capture_cuts`, `replans`): **più confini possono rallentare il primo turno**, l'errore che ha chiuso N−28 in AIS.
- Mai un confine dentro il testo di un'immagine.

## Generalizzazione

La regola «all'inizio di un messaggio» non dipende dal modello. Il beneficio cresce con la dimensione dello stato e si annulla per i modelli di sola KV.

## Misure

- **Workload**: W04, W05 con lo scenario `edit` a profondità diverse; W02 e W01 come controllo del primo turno; W08 con più chiamate.
- **Metriche primarie**: token ricalcolati dopo l'edit, TTFT dell'edit, **TTFT del primo turno**.
- **Contatori**: `checkpoint_publications`, `checkpoint_retirements`, `checkpoint_evictions`, `state.entries`, `scheduler.replans`.

## Accettazione e abbandono

- **G0**: ricalcolo dopo un edit ≥ 10% del tempo di sessione in W04 o W05.
- **Accettazione**: TTFT dell'edit −10% o più; primo turno entro +3%; footprint entro +3%; byte scritti su SSD entro +10%; KL entro i limiti dell'oracolo.
- **Abbandono**: qualunque rallentamento del primo turno oltre soglia, oppure `--cache-history-spacing` sufficiente.

## Rischi

| Rischio | Contromisura |
| --- | --- |
| Sfratto di stati più utili | Stesso numero di stati di prima |
| Più scritture su SSD | Contatore dedicato, limite dichiarato |
| Template diversi fra famiglie | Le posizioni arrivano dal rendering; assenti, si torna ai multipli |

**Rollback**: revert. Se cambia il protocollo fra server e motore, i due si promuovono e si annullano insieme.

## Esperimenti

[MISURA-SPLASH] `R-20261228-00-correttezza` • W05 mostra 3 eventi kv_without_state da 32 token. Il peso sul tempo della sessione resta non misurato.

| ID | Scopo | Stato | Rapporto |
| --- | --- | --- | --- |
| E-03-0 | CKPT-0, distanza dalla divergenza | Da eseguire in Fase 0 e 2 | — |
