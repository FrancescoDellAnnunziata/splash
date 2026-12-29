# 02 — Delta reuse fra turni

| Voce | Valore |
| --- | --- |
| Stato | 🔵 In analisi |
| Priorità · Fase | P0 · 1 |
| Livello di correttezza | L1 |
| Dipende da | Fase 0 |
| Riferimenti verificati | Splash `9b9c018a`, AIS `2bdad83cf` |

Etichette, soglie e gradini: [manuale](../AIS_SPLASH_OPERATIVITA.md).

## Obiettivo

Calcolare soltanto ciò che il nuovo prompt aggiunge, anche quando non è una pura estensione. LIVE (scheda [01](01_live.md)) copre il caso append-only; qui si guarda al caso generale.

## In AIS [STORICO-AIS]

- Riuso del prefisso KV e prefill del solo delta; per gli ibridi, ripristino dell'ultimo checkpoint entro il prefisso comune e replay (`AIS:ais/src/ais_encode.hpp:112`).
- Le divisioni in blocchi replicano quelle di llama-server perché lo stato ricorrente ne dipende.
- Sessione Cline di 6 turni: 1,7B −29%, MoE −15%. System prompt fra sessioni: 9B 63,4 → 8,0 s, MoE 39,8 → 4,1 s.
- L'eviction del delta è un'altra cosa: riduce il contesto, appartiene alle schede 05 e 08 e non si trasferisce qui.

## In Splash oggi [CODICE]

| Capacità | Dove |
| --- | --- |
| Catena di blocchi KV da 32 token, condivisa per prefisso | `runtime/engine/KvCache.cpp` |
| Stato composito più profondo sul prefisso | `runtime/engine/StateCache.cpp:70` (`acquireDeepest`) |
| Confine effettivo di ripresa | `runtime/engine/Cache.hpp:48` (`resumeBoundary`) |
| Token generati rimessi nel prompt senza ri-tokenizzare | `server/replies.py:36` (`GeneratedTurns`) |
| Testa condivisa fra conversazioni, anche dopo un riavvio | `runtime/engine/Engine.cpp:790` (`headBoundary`), `--persistent-cache` |
| Deduplicazione fra richieste contemporanee | `runtime/engine/Engine.cpp:1193` (`addSharedPrefillBoundaries`) |
| Motivo per cui il riuso si ferma | `cache.reuse_ends` in `/status`, `reuse_end` in `usage` |

La capacità AIS è quindi presente. Il punto debole strutturale di un ibrido resta: **la KV può coprire più token dello stato**, e la differenza si ricalcola.

## Dove può restare un margine

| Perdita | Segnale | Rimedio possibile |
| --- | --- | --- |
| KV presente, stato assente | `kv_without_state` | Confini migliori: scheda [03](03_checkpoint.md) |
| Prefisso che diverge prima del previsto | `prefix_end` più corto del testo comune | Rendering o tokenizzazione: `server/chat_format.py`, `server/tokenization.py` |
| Prefisso sfrattato | `nothing_matched` dopo un riuso precedente | Memoria o SSD: scheda [12](12_adaptive_policy.md) |
| Primo confine a 4.096 token | Prompt sotto 4K modificati verso la fine | Scheda 03 |
| Contenuti variabili in testa: data, percorso, elenco file | `prefix_end` nella testa | Lato client; da documentare, non da aggirare |

[IPOTESI] Nelle sessioni reali la perdita principale è la divergenza del prompt prodotta dal client, non il motore.

## Varianti

| Variante | Idea | Rischio |
| --- | --- | --- |
| DELTA-0 | Misura: classificare i token ricalcolati di W02–W06 per causa | Nessuno |
| DELTA-A | Correggere una divergenza di rendering dimostrata | Basso: Python, L0 sui token |
| DELTA-B | Collocare meglio gli stati | Passa alla scheda 03 |

Non si introduce una seconda cache né un'indicizzazione per contenuto: violerebbe «una regola per tutti i casi» e il vincolo 1 dell'[architettura](../ARCHITETTURA.md) §12.

## Invarianti e DFlash2

- `planDraftContext` decide quante righe prima della fine servono al draft: un delta corto può comunque richiedere la finestra dallo stato ripristinato. Si verifica che `restore_skipped` cresca solo quando il delta supera 2.048 token.
- Un blocco condiviso rappresenta sempre il prefisso completo.
- `cache_salt` diverso significa nessuna condivisione.

## Generalizzazione

DELTA-0 si applica a ogni famiglia. Per i modelli senza stato ricorrente `kv_without_state` dovrebbe restare quasi nullo: è un buon controllo del metodo. I modelli a finestra scorrevole aggiungono la coda della finestra.

## Misure

- **Workload**: W02, W03, W04, W05, W06, W08.
- **Metriche primarie**: token ricalcolati per richiesta divisi per causa; TTFT; tempo di sessione.
- **Controllo**: la somma di token riusati e ricalcolati deve dare il prompt.

## Accettazione e abbandono

- **G0**: si procede se una singola causa correggibile vale ≥ 10% del tempo di sessione in almeno un workload realistico.
- **Accettazione DELTA-A**: stessi token del rendering di riferimento, nessuna regressione degli altri client, `make check` verde.
- **Abbandono**: se la perdita è nei contenuti variabili del client, si documenta e si chiude.

## Rischi

Un rendering «più riusabile» ma diverso dal template ufficiale cambia ciò che il modello legge: la fedeltà al template prevale sempre sul riuso.

**Rollback**: revert; nessun formato su disco cambia.

## Esperimenti

[MISURA-SPLASH] `R-20261228-00-riuso` • W03 storico senza perdita da stato assente. Conteggi confermati in `R-20261228-00-warmbis` e `R-20261228-00-warmter`, blocco temporale incompleto. Separare testo nuovo e ricalcolo negli edit.

[MISURA-SPLASH] `R-20261228-00-prefissi` • Registrare il confine effettivamente riusato. Non mescolare output a freddo e a caldo nel controllo di identità.

| ID | Scopo | Stato | Rapporto |
| --- | --- | --- | --- |
| E-02-0 | DELTA-0, cause del ricalcolo | Da eseguire in Fase 0 e 1 | — |
