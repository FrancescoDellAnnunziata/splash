# Architettura: AIS e Splash a confronto

Mappa tecnica per decidere **dove** intervenire e **che cosa esiste già**. Verificata leggendo i sorgenti di Splash al commit `9b9c018a` (1.9.2) e di AIS al commit `2bdad83cf`. Le etichette sono definite in [AIS_SPLASH_OPERATIVITA.md](AIS_SPLASH_OPERATIVITA.md) §3; dove manca, un'affermazione sul comportamento del codice è **[CODICE]**.

## 1. Due motori diversi

| Aspetto | AIS | Splash |
| --- | --- | --- |
| Base | Fork di llama.cpp, grafo ggml ricostruito per batch | Motore nativo C++/Metal 4 con frontend Python |
| KV | Celle per sequenza; rimozione e compattazione possibili | Pagine da 32 token, catena di blocchi condivisi per prefisso |
| Stato ricorrente | Serializzato nell'host con le API di stato | Celle GPU con doppia parità, codec INT8, cattura nel comando di decode |
| Attenzione sparsa Qwen4 | Maschera densa, poi indici diretti (27 dicembre) | Liste di blocchi e selezione radix native |
| Speculazione | MTP, n-gram | DFlash2 ad albero, lookup sul testo, budget di verifica misurato |
| Selezione del contesto | Relevance, micro-prefill, hotset, eviction | Nessuna riduzione del contesto oltre alla QSA del modello |
| Configurazione | Molte variabili `AIS_*` | Poche opzioni, regole uniche, riscontro misurato |
| Memoria | Policy per modello | Piano all'avvio, registro e governatore, spill su SSD |

Conseguenza: AIS ha dovuto aggiungere a llama.cpp cose che Splash possiede. Il trasferimento utile non è il codice ma, scheda per scheda, **l'idea residua** che Splash non copre.

## 2. Il modello prioritario

Qwen4-35B-A3B, `runtime/model/Qwen4Exp.hpp:134` (`kQwen4_35BLayout`):

| Proprietà | Valore | Conseguenza |
| --- | --- | --- |
| Strati | 40: 30 GDN ricorrenti, 10 di attenzione completa (uno ogni 4, l'ultimo compreso) | Lo stato dipende da **ogni** token letto |
| Hidden | 2.048, con 4 flussi di hyper-connection | Il confine fra due strati è largo 8.192 valori per token |
| Attenzione | 16 teste query, 2 teste KV, dimensione 256 | KV piccola |
| QSA | Blocchi di 4 token, i migliori 512 per riga | Attiva oltre 512 blocchi completi, cioè oltre circa 2.048 token |
| MoE | 256 esperti per strato, 8 per token | Domina il prefill; gli esperti possono stare su SSD |
| PLE | Tabella n-gram (3-grammi, strato 1), 11,5 GB | Letta da SSD; richiede token contigui |
| Contesto nativo | 1.048.576 | Nessun YaRN |
| Draft | DFlash2, blocco di 8 righe, finestra di 2.048 token | §5 |

Costi per token e per stato:

| Grandezza | Valore | Fonte |
| --- | ---: | --- |
| KV INT8 | 11.040 B/token | [UPSTREAM] |
| di cui indice QSA | 640 B/token | [CALCOLO] 10 strati × 128 × 2 B / 4 token |
| KV NVFP4 | 6.400 B/token, −42% | [UPSTREAM], [CALCOLO] |
| KV INT8 a 64K / 128K token | 690 / 1.380 MiB | [CALCOLO] |
| Stato di una lane attiva | 161 MiB, 101 con `--state-format bf16` | [UPSTREAM] |
| Parte ricorrente fp32 / INT8 | 60 / 15 MiB | [CALCOLO] 30 × 32 × 128 × 128 × 4 o 1 B |
| Confine fra due strati | 16 KiB/token in bf16, 32 in fp32 | [CALCOLO] 4 × 2.048 valori |

## 3. Percorso di una richiesta in Splash

| Passo | Dove | Che cosa succede |
| --- | --- | --- |
| Rendering e token | `server/frontend.py`, `server/chat_format.py`, `server/tokenization.py` | Template, `cache_salt`, posizione della testa (system prompt e strumenti), marca di apertura delle tool call |
| Riuso dei turni generati | `server/replies.py:36` (`GeneratedTurns`) | Rimette nel prompt i token esatti generati dal modello, non una nuova tokenizzazione |
| Protocollo | `runtime/engine/Protocol.hpp`, `runtime/engine/Types.hpp` | `EngineRequest`: `headTokens`, `callOpening`, `generationPromptTokens`, `cacheSalt` |
| Ammissione e lookup | `runtime/engine/Engine.cpp:878` (`Engine::admit`), `runtime/engine/Engine.cpp:1023` (`completeAdmission`) | Prefisso KV più lungo, stato composito più profondo su di esso, ripristino |
| Piano dei confini | `runtime/engine/Engine.cpp:1146` (`configureDraftStatePlan`) | Dove catturare gli stati, e quali righe servono al draft |
| Prefill | `runtime/model/Qwen4ExpTarget.cpp:198` (`addPrefill`) | Gruppi di blocchi da 2.048 righe, passate per strati quando gli esperti sono in streaming |
| Decode | `runtime/model/Runtime.cpp:2488` (`proposeChain`), `runtime/model/Runtime.cpp:2618` (`chooseStep`) | Proposte da grammatica, lookup e draft; numero di righe scelto dal costo misurato |
| Cattura | `runtime/model/Runtime.cpp:2811` (`encodeDecodeCaptures`) | A ogni pagina, dentro il comando di decode |
| Fine | `runtime/engine/Engine.cpp:2084` (`Engine::finish`) | Pubblica o declassa lo stato della risposta, tiene un'alternativa |

## 4. Stato, checkpoint e ripresa

**Uno stato composito** contiene la cella GDN (di norma in codici INT8), lo stato ausiliario di Qwen4 (storia PLE e chiavi pendenti dell'indice QSA) e la finestra del draft. È valido solo su un confine di 32 token.

Una ripresa ha bisogno sia della KV sia di uno stato allo stesso confine. Se c'è più KV che stato, i token fra i due **si ricalcolano**: `/status` lo conta in `cache.reuse_ends.kv_without_state`. È la grandezza chiave per le schede 01, 02 e 03.

Stati che Splash conserva già:

| Stato | Dove | Vita |
| --- | --- | --- |
| Punto di replay del prompt | `runtime/engine/Engine.cpp:785` (`promptReplayBoundary`) | Ordinario; ultima pagina intera prima del generation prompt |
| Checkpoint di prefill | `runtime/engine/Engine.hpp:56` (`prefillCheckpointTokens`) | Usa e getta, ogni 4.096 token |
| Testa: system prompt e strumenti | `runtime/engine/Engine.cpp:790` (`headBoundary`) | Condivisa fra conversazioni; su SSD con `--persistent-cache` |
| Prefissi condivisi con richieste in attesa | `runtime/engine/Engine.cpp:1193` (`addSharedPrefillBoundaries`) | Ordinari |
| Risposta, a ogni pagina generata | `runtime/engine/Engine.cpp:1403` (`publishReply`) | Rotante: ognuno ritira il precedente |
| Riserva prima della prima tool call | `runtime/engine/Engine.cpp:1637` (`followCall`) | Finché un prompt successivo la supera |
| Alternativa a riposo, prompt o risposta | `runtime/engine/Cache.cpp:2432` (`idleAlternative`) | Finché l'host ha margine |
| Storia sparsa su SSD | `runtime/engine/Cache.hpp:578` (`kSparseHistoryTokens`) | Ogni 8.192 token, da 4K con `--cache-history-spacing` |

**Il client conta.** Lo stato della risposta serve solo se il prompt successivo riproduce la risposta token per token. Un client che scarta il ragionamento riparte dal punto di replay del prompt: `rendersReplies` lo rileva per conversazione.

**Percorso ordinario e ripiego.** La cattura ordinaria avviene **sulla GPU durante il decode**, con una prenotazione per pagina (`runtime/engine/EngineMemory.cpp:728`, `reserveReplyCapture`). Il percorso con copie host (`runtime/model/Runtime.cpp:3808`, `borrowReply`; `runtime/engine/Engine.cpp:2065`, `saveStagedReply`; `runtime/model/QwenState.cpp:549`, `saveReply`) è un ripiego: scatta solo quando l'host rifiuta la memoria a una lane sola e residente. La roadmap iniziale lo considerava il percorso principale; la correzione è D-004.

**La ripresa non è bit-identica.** Distanza KL rispetto a un prefill a freddo per la ripresa dallo stato della risposta, Qwen4-35B-A3B UD-Q4_K_M, M5 Pro [UPSTREAM]: 8,2e-3 dai codici INT8, 2,6e-3 dal formato di esecuzione, 1,5e-3 da uno stato bf16. Il limite dell'oracolo è 5,7e-2.

## 5. DFlash2

Il draft legge gli hidden catturati da alcuni strati del target e propone un blocco di 8 righe; il target verifica un albero di al più 16 righe e ne accetta un cammino.

| Elemento | Dove | Ruolo |
| --- | --- | --- |
| Finestra | `runtime/model/DraftContextPlan.cpp` (`planDraftContext`) | Quali righe del prefill alimentano il draft; 2.048 token |
| Anelli e finestra | `runtime/model/QwenState.cpp` | Gli anelli servono in esecuzione; la finestra, più piccola, sta negli stati in cache |
| Ricostruzione | `runtime/model/Runtime.cpp:3296` (`beginRestore`) | Dopo una ripresa gli anelli si ricalcolano dalla finestra |
| Anticipo | `runtime/model/Runtime.cpp:2423` (`encodeDraftAhead`) | Il draft del ciclo successivo parte in coda al comando corrente |
| Lookup | `runtime/model/LookupProposals.hpp` (`LookupIndex`) | Continuazione dell'ultima occorrenza del suffisso, da 3 a 64 token |
| Accettazione | `runtime/model/LookupProposals.hpp` (`LookupAcceptance`), `runtime/model/VerifyBudget.cpp` | Probabilità apprese dai cicli reali |
| Costo | `runtime/model/StepCosts.cpp` | Righe per ciclo scelte sul costo misurato all'avvio e in servizio |

La decodifica n-gram di AIS, la sua adattività e i token forzati dalla grammatica hanno quindi già un equivalente nativo e coordinato con il draft.

## 6. QSA

`runtime/model/Qwen4ExpTarget.cpp:510` (`addPrefillQsa`) e `runtime/model/Qwen4ExpTarget.cpp:609` (`addDecodeQsa`) proiettano query e chiavi, uniscono le chiavi di 4 token in una chiave di blocco, danno un punteggio a tutti i blocchi completi, ne scelgono 512 per riga con una selezione radix e passano liste di blocchi ai kernel sparsi (`runtime/ops/BlockIndexer.hpp`, `runtime/metal/kernels/common/sparse_attention_tile.h`).

- Il costo di lettura della KV per riga è **limitato**: 512 × 4 × 1.040 B ≈ 2 MiB per strato [CALCOLO].
- Il costo dell'indice **cresce** con il contesto: 80 MiB letti per passo su 10 strati a 128K token [CALCOLO].
- La maschera di bit dei blocchi scelti esiste già: è un segnale di rilevanza a costo quasi nullo, tema della scheda [04](optimizations/04_relevance_metal.md).

Il passaggio AIS da maschere dense a indici diretti è quindi già parte del disegno di Splash.

## 7. Righe morte nel prefill

`runtime/model/QwenTarget.cpp:273` (`planOutputRows`): nell'ultimo strato, se è di attenzione completa e il draft non lo cattura, solo l'ultima riga di ogni sequenza produce un'uscita; le altre scrivono la KV e si fermano lì. È l'unico salto **esatto** possibile su Qwen4: negli altri strati ogni riga alimenta uno stato ricorrente o la KV di uno strato successivo. Ogni riduzione ulteriore è un'approssimazione (scheda [05](optimizations/05_micro_prefill.md)).

## 8. Memoria

All'avvio `runtime/engine/StreamedMemoryPlan.cpp` divide il budget fra pesi, arene, riserve, pavimenti, esperti, PLE, KV e stati. In servizio `runtime/engine/MemoryLedger.cpp` e `runtime/engine/MemoryGovernor.cpp` spostano memoria fra i conti secondo la pressione dell'host.

Su 32 GiB [UPSTREAM, da `docs/validate.md`]: UD-Q4_K_M pesa 33.555 MiB, di cui 10.986 di PLE e 19.233 di esperti. La PLE resta in streaming; residenza misurata in [BASELINE §8.1](BASELINE.md), attesa esclusiva ancora non misurata in `R-20261229-14-attese`. Su un Mac da 24 GB ogni GiB di esperti in più accelera il decode dell'11–23% [UPSTREAM]: scheda [14](optimizations/14_expert_streaming.md).

Le arene di prefill sovrappongono già le fasi nella stessa regione (`runtime/model/RuntimeArenas.hpp`, `TargetPhase`): un tensore letto dopo la propria fase va dichiarato persistente. Vale per ogni buffer aggiunto dalle schede 05 e 06.

## 9. Che cosa cambia su questo Mac

M4, famiglia GPU Apple9, 10 core. Alcuni percorsi veloci di Splash richiedono Apple10 (M5) o successivi:

| Percorso | M5 e successivi | M4 |
| --- | --- | --- |
| `--activations auto` che arrotonda a INT8 | Sì | No: `auto` non arrotonda |
| Kernel dedicati `sparse_chunk` nel prefill | Sì | No |
| Selezione QSA per codici INT8 | Sì | No |

Le tabelle di `docs/performance.md` per M5 Max e M5 Pro non sono quindi un riferimento per questa macchina.

## 10. Corrispondenze

| # | AIS | Equivalente in Splash | Idea residua da misurare |
| ---: | --- | --- | --- |
| 01 | `AIS:ais/src/ais_encode.hpp:112` (`ais_exact_recr_prefill`), modalità «live» | Cattura per pagina e ripresa | Tenere la lane fra due turni |
| 02 | Stesso percorso, restore del checkpoint | Cache a blocchi, stati, `GeneratedTurns` | Ridurre `kv_without_state` |
| 03 | Checkpoint prima dei messaggi utente e a fine prompt | §4, otto tipi di stato | Confini semantici al posto dei multipli di 4.096 |
| 04 | Relevance fusa, `AIS:src/llama-graph.cpp:3322`, `AIS:ggml/src/ggml-metal/kernels/fa_common.metal` | Punteggi e maschere QSA | Aggregare la selezione come segnale |
| 05 | Scout e ripresa, `AIS:ais/src/ais_snapkv_infer.hpp:489` | Solo le righe morte esatte (§7) | Approssimazione a perimetro stretto |
| 06 | Riuso dello scout, stesso file | Arene sovrapposte | Dipende da 05 |
| 07 | `AIS:ais/src/ais_snapkv.hpp:232` (`DecodeWorksetState`) | QSA; cache calda dei blocchi su SSD, `runtime/model/KvBlockCache.cpp` | Preselezione dei blocchi da valutare |
| 08 | Compattazione delle celle | Pagine, estensioni, spill, NVFP4 | Nessuna, finché 07 non dimostra un bisogno |
| 09 | `AIS:ais/src/ais_agent.hpp:108` (`ais_protected_span_mask`) | Nessuna riduzione, quindi nulla da proteggere | Contratto preliminare per 04–08 |
| 10 | MTP, n-gram | DFlash2, lookup, budget | Taratura su M4 |
| 11 | Classi agentiche e fasi di output | Testa, riserva, turni generati, lookup | Sessioni lunghe con edit |
| 12 | `AIS:ais/src/ais_runtime_caps.hpp:39`, `AIS:ais/src/ais_omni_policy.hpp:52` | Proprietà del layout, costi misurati, registro memoria | Regole mancanti emerse dalle misure |
| 13 | `AIS:ais/src/ais_cotcut.hpp` | Livelli, tetto, `ThinkingCutoff` | Curva correttezza/tetto |
| 14 | Lettori SSD, cache degli esperti | `runtime/model/ExpertStore.cpp` | Ripartizione della memoria su 32 GiB |

La tabella copre le schede; l'inventario completo di AIS, comprese le voci senza scheda, è in [COPERTURA_AIS.md](COPERTURA_AIS.md).

## 11. Osservabilità già disponibile

`/status` copre quasi tutto ciò che la Fase 0 richiede; le definizioni sono in `docs/api.md`.

| Domanda | Campi |
| --- | --- |
| Quanto prompt si riusa, e perché ci si ferma | `cache.reused_tokens`, `cache.prompt_tokens`, `cache.reuse_ends` |
| Dove va il tempo al primo token | `metrics.ttft_parts_ms`: `own_prefill`, `claim_wait`, `decode`, `other_prefill`, `unit_wait`, `rest` |
| Quante catture e pubblicazioni | `state_captures`, `replay_state_publications`, `checkpoint_publications`, `checkpoint_retirements`, `deduplicated_state_publications` |
| Costo del draft alla ripresa | `draft_context`, `restore_skipped` |
| Speculazione | `metrics.drafted_tokens`, `accepted_draft_tokens`, `draft_acceptance_rate`, `verify_rows` |
| Decode | `metrics.decode_cycle_ms`, `decode_gap_causes`, `model_timing` |
| Esperti e PLE | `streamed_experts`, `streamed_table`, `disk.weights_read_bytes` |
| Memoria | `memory_plan.budget`, `memory_governor`, `host_telemetry.phys_footprint_bytes` |
| Host | `thermal_state`, `memory_pressure` |

Manca, e andrebbe aggiunto solo se la Fase 0 lo dimostra necessario: il tempo del singolo ripristino di stato, il tempo GPU attribuito alle catture, il numero di token ricalcolati per richiesta fra stato e KV. Il primo e il terzo si possono derivare dal lato client e da `usage`.

## 12. Vincoli da non violare

1. Un blocco KV condiviso rappresenta il prefisso **completo**: una KV calcolata su un contesto ridotto non può entrare nella cache comune.
2. Le posizioni logiche restano contigue per la tabella delle pagine e per l'indice QSA; togliere token fisicamente rompe entrambi.
3. Lo stato di uno strato GDN dipende da tutti i token precedenti e dalla loro divisione in blocchi.
4. La PLE legge 3-grammi: allo strato 1 i token devono essere contigui.
5. Un comando in volo possiede i propri buffer: nessuna scrittura host prima della fine.
6. Le regole DFlash2 di [AIS_SPLASH_OPERATIVITA.md](AIS_SPLASH_OPERATIVITA.md) §12.
