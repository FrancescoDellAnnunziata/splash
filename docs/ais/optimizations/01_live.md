# 01 — LIVE: continuazione fra turni

| Voce | Valore |
| --- | --- |
| Stato | 🔵 In analisi |
| Priorità · Fase | P0 · 1 |
| Livello di correttezza | L1 |
| Dipende da | Fase 0 |
| Riferimenti verificati | Splash `9b9c018a`, AIS `2bdad83cf` |

Etichette, soglie e gradini: [manuale](../AIS_SPLASH_OPERATIVITA.md). Contesto: [architettura](../ARCHITETTURA.md) §4.

## Obiettivo

Quando il turno N+1 estende esattamente il turno N, pagare solo i token nuovi.

## In AIS [STORICO-AIS]

`ais_exact_recr_prefill` (`AIS:ais/src/ais_encode.hpp:112`) riconosce che il prompt estende tutti i token in memoria e prosegue dallo stato vivo (`kind = "live"`). Con `AIS_TRIAL_LIVE_ONLY` salta anche i checkpoint serializzati nell'host.

- Qualificato solo per crescita causale, ragionamento spento, temperatura 0, senza speculazione, entro il perimetro M0 da 4K.
- Riuso ibrido con registrazione della coda generata: TTFT del secondo turno 8,3 → 0,85 s sul 9B, 27,7 → 2,6 s sul 27B, dove la cache vanilla dava 2,1 s.
- **Non è mai stato qualificato insieme alla speculazione**: con DFlash2 si parte da zero.

## In Splash oggi [CODICE]

Alla fine di un turno lo stato della risposta è già in cache, catturato durante il decode a ogni pagina di 32 token:

| Passo | Dove |
| --- | --- |
| Prenotazione per pagina | `runtime/engine/EngineMemory.cpp:728` (`reserveReplyCapture`) |
| Cattura nel comando di decode | `runtime/model/Runtime.cpp:2811` (`encodeDecodeCaptures`) |
| Pubblicazione rotante | `runtime/engine/Engine.cpp:1403` (`publishReply`) |
| Fine e promozione | `runtime/engine/Engine.cpp:2084` (`Engine::finish`) |
| Ripresa | `runtime/model/QwenState.cpp:743` (`beginRestore`), `runtime/model/QwenState.cpp:724` (`restore`) |

Il turno N+1 paga ancora:

1. cattura e quantizzazione INT8 a ogni pagina, durante il turno N;
2. decodifica dei codici (circa 15 MiB [CALCOLO]) e copia della finestra del draft;
3. ricostruzione degli anelli del draft dalla finestra, fino a 2.048 righe;
4. replay dei token fra l'ultimo confine e la fine della risposta: al massimo circa una pagina, più il template;
5. ammissione, attesa del comando, un blocco di prefill in più o più largo.

Il ripiego con copie host (`saveStagedReply`, `saveReply`) interviene solo se l'host rifiuta memoria a una lane sola (D-004).

**Limite che nessuna variante supera**: se il client non rimanda la risposta token per token, per esempio perché scarta il ragionamento, lo stato della risposta è inutilizzabile.

## Ipotesi

[IPOTESI] Su M4, con esperti in streaming, il costo dominante di un turno breve è il prefill minimo dei token nuovi, che LIVE non elimina. Il margine di LIVE potrebbe essere sotto il 10% della sessione. **Va misurato prima di scrivere codice.**

## Varianti, in ordine

| Variante | Idea | Interviene su | Rischio |
| --- | --- | --- | --- |
| LIVE-0 | Solo misura: scomporre il TTFT di un turno append-only | Nulla | Nessuno |
| LIVE-C | **Lane parcheggiata**: a fine turno, se la lane è sola e l'host ha margine, resta assegnata alla conversazione; un prompt che la estende prosegue senza ripristino | `Engine::finish`, `Engine::admit`, ciclo di vita in `runtime/engine/Scheduler.cpp`, conti in `runtime/engine/MemoryLedger.cpp` | Alto |
| LIVE-D | Stato della risposta tenuto nel formato di esecuzione finché è l'unico punto di ripresa | `runtime/model/QwenState.cpp` | Medio: 45 MiB in più [CALCOLO] |
| LIVE-B | Nel solo ripiego, cedere i buffer invece di copiarli | `Runtime::finishReply` | Basso, ma margine raro |

LIVE-C elimina i punti 2–4 e, numericamente, evita i codici: upstream misura KL 2,6e-3 dal formato di esecuzione contro 8,2e-3 dai codici [UPSTREAM].

### Contratto di LIVE-C

Si prosegue dalla lane solo se **tutte** valgono:

- il prompt nuovo contiene come prefisso esatto tutti i token della lane, compreso l'ultimo campionato, che non è ancora nella KV;
- stessi `cache_salt`, modello, formati, immagini;
- nessun'altra richiesta attende; pressione normale;
- la coda speculativa è conclusa (`dropDraftAhead`);
- la penalità e il lookup si ricostruiscono per la nuova richiesta.

Si libera la lane, **dopo** avere lasciato lo stato in cache come oggi, se arriva un'altra richiesta, se la memoria serve, allo scadere del rilascio per inattività, a cancellazione, errore o arresto. La lane parcheggiata è un acceleratore: perderla riporta al comportamento attuale.

Vincolo di spazio: `runtime/engine` ha 1.693 righe residue nel bilancio.

## Invarianti e DFlash2

- Target e draft fermi allo stesso token; finestra completa ([manuale](../AIS_SPLASH_OPERATIVITA.md) §12).
- La lane parcheggiata tiene gli anelli: nessun altro può prenderli dal pool.
- Prova dedicata: accettazione dei primi 256 token del turno N+1, a parità di testo, con ripresa ordinaria e con lane viva. Una differenza sistematica indica anelli incoerenti.

## Generalizzazione

Vale per ogni modello, ma il beneficio cresce con lo stato ricorrente: 46,9 MiB per stato su Qwen3.8-27B [UPSTREAM]. Dove non c'è stato ricorrente il guadagno si riduce al replay e al draft.

## Misure

- **Workload**: W02 a 2K, 8K, 32K con turni nuovi da 32, 256 e 1.000 token; `drift` per la concordanza; W12; W13 per la contesa.
- **Metriche primarie**: TTFT del turno, tempo di sessione.
- **Contatori**: `metrics.ttft_parts_ms`, `cache.reuse_ends`, `draft_context`, `state_captures`, `thermal_state`.
- **Margine**: TTFT del turno meno TTFT di un prefill con gli stessi token nuovi e lo stesso prefisso in cache.

## Accettazione e abbandono

- **G0**: si procede solo se il margine vale ≥ 10% del tempo di sessione o del TTFT in W02 con turni da 256 token.
- **Accettazione**: soglia di sessione o TTFT, KL entro 5,7e-2 e non peggiore della ripresa ordinaria, accettazione del draft invariata entro il rumore, zero contaminazioni, memoria a riposo entro +3%.
- **Abbandono**: margine sotto soglia → 🔴 «già coperta»; oppure più di 1.000 righe nette in `runtime/engine`.

## Rischi

| Rischio | Contromisura |
| --- | --- |
| Riuso della lane da parte di un'altra conversazione | Confronto dei token e del salt, test con prefissi uguali |
| Memoria occupata a riposo | Rilascio immediato su richiesta del registro |
| Blocco della coda | La lane parcheggiata non conta come occupata per l'ammissione |
| Deriva numerica su molti turni | `drift` lungo, confronto periodico a freddo |

**Rollback**: revert del commit; nessun formato su disco cambia.

## Esperimenti

| ID | Scopo | Stato | Rapporto |
| --- | --- | --- | --- |
| E-01-0 | LIVE-0, margine | Da eseguire in Fase 0 e 1 | — |
