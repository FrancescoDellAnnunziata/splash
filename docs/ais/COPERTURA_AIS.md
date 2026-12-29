# Copertura di AIS

Risponde a una sola domanda: **abbiamo perso qualcosa di AIS?** Ogni famiglia di funzioni AIS ha qui una riga e un esito. Se una voce non compare, è una lacuna da segnalare.

**Fonti**, lette il 28 dicembre 2026 su `2bdad83cf` con le modifiche locali: `AIS:ais/AIS_PRODUCT_MAP.md`, `AIS:ais/docs/architecture/lightindexer.md`, `AIS:ais/docs/OPTIMIZATIONS_STATUS.md`, `AIS:ais/NEXT_STEPS.md`, `AIS:ais/q435/FASE5.md`, `AIS:ais/prove_fallite/README.md` e le intestazioni dei sorgenti in `ais/src/`.

**Limite.** I rapporti grezzi AIS successivi al 20 ottobre 2026 sono citati da quei documenti ma quasi tutti assenti dalla copia locale. I numeri di novembre e dicembre vengono quindi dai riassunti: sono [STORICO-AIS], non ricontrollati sui dati.

## 1. Lacune trovate il 28 dicembre 2026

La roadmap iniziale elencava dodici ottimizzazioni e la documentazione le ha seguite senza confrontarle con l'inventario completo. Il confronto ha fatto emergere:

| # | Che cosa mancava | Perché conta | Dove è finito |
| ---: | --- | --- | --- |
| 1 | Streaming degli esperti da SSD | Su 32 GiB può decidere la velocità del decode più di ogni altra scheda | Scheda [14](optimizations/14_expert_streaming.md), D-018 confermata |
| 2 | Completamento esatto a riposo dopo un prefill ridotto | Attenua l'obiezione principale al micro-prefill | Scheda [05](optimizations/05_micro_prefill.md) |
| 3 | Taglio del ragionamento sul modello fratello da 180B | L'esito è più favorevole di quelli riportati | Scheda [13](optimizations/13_thinking.md) |
| 4 | Ordine per stabilità: parti ferme in testa, parte in lavorazione in fondo | Riduce il ricalcolo dopo un edit senza toccare il motore | Scheda [11](optimizations/11_coding_agent.md), AG-D |
| 5 | Audit AIS sulla maschera dell'hotset | Due numeri della scheda 07 misuravano una maschera inerte | Scheda [07](optimizations/07_hotset.md), corretta |
| 6 | Controllo dei cicli ripetitivi | Un ragionamento in ciclo consuma tutto il limite di uscita | Scheda [13](optimizations/13_thinking.md), da contare in W16 |
| 7 | Una decina di linee chiuse | Senza registro si rischia di riprovarle | [ESPERIMENTI_SCARTATI.md](ESPERIMENTI_SCARTATI.md) §2.6 |

## 2. Coperte da una scheda

| AIS | Scheda |
| --- | ---: |
| Prefill esatto ricorrente, continuazione viva | 01 |
| Riuso del delta fra turni, eviction sicura | 02 |
| Checkpoint ricorrenti in GPU e in RAM, a fine prompt, per edit finali, per documenti alternati | 03 |
| Relevance fusa in decode e prefill, cattura sui turni delta | 04 |
| Micro-prefill, stadi progressivi, completamento a riposo, regola delle pause | 05 |
| Riuso dei buffer dello scout | 06 |
| Hotset di decode, per fase, con span fissate | 07 |
| Compattazione, KV Q8, archivio KV compresso | 08 |
| Guardia esatta, span protette, testo esatto per gli agenti | 09 |
| MTP, n-gram davanti alla testa, controllore adattivo | 10 |
| Classi agentiche, ordine per stabilità, turni superati | 11 |
| Capacità del modello, policy, profili `exact`, `balanced`, `memory` | 12 |
| Tagli, tetto, instradamento del ragionamento, controllo dei cicli | 13 |
| Streaming degli esperti, lettori SSD, cache esperti | 14 |

## 3. Già presenti in Splash, senza scheda

Verificate nel codice o nella documentazione di Splash: nessun lavoro previsto.

| AIS | Equivalente in Splash |
| --- | --- |
| Persistenza KV fra riavvii, system prompt fra sessioni, tetto dello store | `--persistent-cache`, `--max-cache-disk`, testa condivisa (`runtime/engine/Engine.cpp:790`) |
| Cache dei prefissi fra conversazioni | Cache a blocchi (`runtime/engine/Cache.hpp`) |
| Più sessioni e versamento su SSD | Lane, sospensione, spill (`runtime/engine/KvPageTier.hpp`) |
| Contesto elastico | Estensioni KV a crescita (`runtime/engine/KvPool.hpp`) |
| Scelta dei kernel misurata sul Mac, tile di attenzione e MoE per M4 | Calibrazione per Apple9 fino a 10 core (`runtime/ops/KernelCalibration.hpp:215` (`kApple9SmallGpuCores`)) e costi misurati |
| Indici QSA al posto della maschera, idea AIS del 26 dicembre | `runtime/ops/BlockIndexer.hpp`, D-009 |
| Risposta HTTP immediata durante il prefill | Segnale di vita ogni due secondi (`server/server.py:95` (`SSE_KEEPALIVE_SECONDS`)) |
| Rigenerazione ed edit dell'ultimo messaggio | Punto di replay e alternativa a riposo (`runtime/engine/Cache.cpp:2432` (`idleAlternative`)) |
| Limite ai pixel delle immagini | `--max-image-pixels` |

Due funzioni AIS **non** hanno un equivalente e non riguardano le prestazioni del motore: l'API nativa di Ollama e la preparazione all'avvio dei system prompt già noti. La seconda si ottiene con una richiesta breve inviata dopo l'avvio.

## 4. Lato client, fuori dal motore

| AIS | Nota |
| --- | --- |
| Registri strutturati, copia locale di codici, verifica e nuovo tentativo (`ais/q435/`) | Il nuovo tentativo è THINK-B, scheda 13 |
| Ordine per stabilità | AG-D, scheda 11 |
| Recupero BM25 e simboli per testi più grandi del contesto | Utile solo oltre la finestra, che in Splash è molto più ampia |
| Mappa del contesto, editor di documenti, agente con IDE | Applicazioni, non ottimizzazioni |

## 5. Non applicabili o chiuse

Motivi e condizioni di riapertura in [ESPERIMENTI_SCARTATI.md](ESPERIMENTI_SCARTATI.md): vista a interruttori, unità con KV propria, selettore KV a pagine, tagli sui token immagine, minificazione del testo, deduplicazione, shortlist del vocabolario, sparsità e salto di strati.

## 6. Manutenzione

Una voce AIS nuova o dimenticata entra **prima** in questa tabella, poi in una scheda o nel registro degli scartati. Se AIS cambia commit si rilegge almeno `AIS:ais/docs/OPTIMIZATIONS_STATUS.md`.
