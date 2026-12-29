# Stato del progetto

Unica fonte dello stato corrente. Si aggiorna alla fine di ogni sessione ([manuale](AIS_SPLASH_OPERATIVITA.md) §15.3).

**Ultimo aggiornamento**: 29 dicembre 2026, E-14-9 (`R-20261229-14-cache`) in bozza, runner verificato staticamente. E-14-7 inconcludente per timeout del profiler.

## In breve

Per ripartire leggere il bilancio delle schede (`R-20261228-00-margini`) e il [piano per la prossima sessione](PROSSIMA_SESSIONE.md). Vedi la [guida ai rapporti locali](README.md).

| Voce | Stato |
| --- | --- |
| Fase corrente | Fase 0, misure prestazionali sospese |
| Prossima azione | Concordare adattamento e collaudo offline del runner E-14-9, nessuna replica automatica. W03 da recuperare, W02 sospeso (D-020) ([PROSSIMA_SESSIONE.md](PROSSIMA_SESSIONE.md)) |
| Prime misure Splash | [MISURA-SPLASH] `R-20261228-00-build`, `R-20261228-00-memoria`, `R-20261228-14-esperti`, `R-20261228-00-rumore` |
| Codice modificato | Nessuno |
| Ottimizzazioni promosse | Nessuna |
| Sessioni o processi attivi | Nessuno |

## Ottimizzazioni

| # | Ottimizzazione | Stato | Ultimo fatto accertato | Prossimo passo |
| ---: | --- | --- | --- | --- |
| 01 | [LIVE](optimizations/01_live.md) | 🔵 | La cattura è già sulla GPU; il ripiego con copie è raro | Margine, E-01-0 |
| 02 | [Delta reuse](optimizations/02_delta_reuse.md) | 🔵 | [MISURA-SPLASH] `R-20261228-00-riuso` • W03 storico senza KV persa per stato assente | Verificare su blocco completo e W02 |
| 03 | [Checkpoint](optimizations/03_checkpoint.md) | 🔵 | Coperti testa e prima tool call; scoperto l'edit nel mezzo | Distanza dalla divergenza, E-03-0 |
| 04 | [Relevance Metal](optimizations/04_relevance_metal.md) | 🔵 | Pipeline di selezione identificate • `R-20261229-04-qsa` | Profilo W14 separato |
| 05 | [Micro-prefill](optimizations/05_micro_prefill.md) | 🔵 | MP-0, limiti sulle righe e costo temporale aperto • `R-20261229-05-moe` | Profilo per strato e SPAN-0 |
| 06 | [Buffer scout](optimizations/06_scout_buffers.md) | ⚫ | Nessun buffer scout esiste senza la 05 | Attende 05 |
| 07 | [Hotset](optimizations/07_hotset.md) | 🔵 | Distinti candidati e spill, W14 breve in uscita • `R-20261229-07-hotset` | Verificare spill reale |
| 08 | [Compact KV](optimizations/08_compact_kv.md) | ⚫ | Sotto 128K la soglia di 1 GiB è fuori portata | Attende 07 |
| 09 | [Span esatte](optimizations/09_exact_spans.md) | 🔵 | Copia sensibile al prefisso. Schema JSON insufficiente sui casi sintetici | Suite SPAN-0, E-09-0 |
| 10 | [DFlash2](optimizations/10_dflash2.md) | 🔵 | Separati batch e cicli con proposte, CostLine in streaming • `R-20261229-10-cicli` | Completare DF-0 con baseline valida |
| 11 | [Coding agent](optimizations/11_coding_agent.md) | 🔵 | Nessuna modalità speciale ammessa | Sessione a copione, E-11-0 |
| 12 | [Politiche adattive](optimizations/12_adaptive_policy.md) | 🔵 | Splash è già adattivo; mancano condizioni nuove | Attende una scheda 🟢 |
| 13 | [Ragionamento](optimizations/13_thinking.md) | 🔵 | Verificatore e campione sintetico preparati • `R-20261229-13-pilota` | Concordare acquisizione completa prima di W16 |
| 14 | [Esperti in streaming](optimizations/14_expert_streaming.md) | 🔵 | Store parziale [MISURA-SPLASH] `R-20261228-14-esperti` | E-14-9 (`R-20261229-14-cache`) • Concordare runner esterno e poi campagna |

Legenda: ⬜ da studiare · 🔵 in analisi · 🟡 sperimentale · 🟢 validato · 🟣 promosso · 🔴 scartato · ⚫ sospeso.

## Fase 0

| Esperimento | Contenuto | Parte | Stato |
| --- | --- | --- | --- |
| E-00-1 | Worktree, build pulita, identità, guardiano | A, senza modello | Chiuso • `R-20261228-00-build` |
| E-00-2 | Primo avvio, piano di memoria | B, con modello | Chiuso `R-20261228-00-memoria` |
| E-14-0 | Esperti residenti e costo di quelli mancanti | B, subito dopo E-00-2 | Chiuso `R-20261228-14-esperti` |
| E-14-1 | Attese SSD | Offline | Inconcludente `R-20261229-14-attese` |
| E-14-5 | Traccia sintetica | Senza modello | Diagnostico riuscito `R-20261229-14-sincronizzazione` |
| E-14-6 | W01 con traccia | Con modello | Inconcludente `R-20261229-14-pilota` |
| E-14-7 | W01 con pausa | Con modello | Inconcludente `R-20261229-14-pause` |
| E-14-8 | Progetto cache e diagnostica | Offline | Piano pronto (`R-20261229-14-progetto`), misure da concordare |
| E-14-9 | Cache off/on | Preparazione | E-14-9 (`R-20261229-14-cache`), nessun avvio autorizzato |
| E-00-3 | Rumore A/A | B | W01 valido, W02 sospeso, W03 ancora inconcludente `R-20261228-00-warmter` |
| E-00-4 | Baseline prestazionale | B | Tempi sospesi, `R-20261228-00-prefissi`,  `R-20261228-00-correttezza` e `R-20261228-00-funzioni` |
| E-00-5 | Margini per scheda | B, solo analisi | Parziale `R-20261228-00-margini` |
| E-13-0 | Ragionamento: livelli e curva dei tetti | B, campagna separata | Preparazione offline completata, campagna non avviata |
| E-00-6 | Oracolo numerico | Facoltativo, autorizzazione propria | Non avviato |

## Ambiente verificato

Ricontrollato in sola lettura il 29 dicembre 2026. Da ricontrollare all'apertura di ogni sessione.

| Voce | Valore |
| --- | --- |
| `$SPLASH` | `9b9c018a`, branch `mie-modifiche`; unica differenza `docs/ais/`, non tracciata |
| `$AIS` | `2bdad83cf`, con modifiche locali: sola lettura |
| Worktree | Principale e `$BASE` pulito, staccato su `9b9c018a`, .venv collegato. `$ART` presente, nessun `$EXP` |
| `$SPLASH/build/` | **Contaminato, da non usare** (D-006); non cancellato |
| Pesi e draft | Installati ([BASELINE.md](BASELINE.md) §1.3) |
| Host | AC, nessun avviso termico, pressione 1, swap 0, Circa 31 GiB liberi dopo esportazione [MISURA-SPLASH] `R-20261229-14-pause` |

## Blocchi e rischi aperti

| # | Voce | Effetto | Chi decide |
| ---: | --- | --- | --- |
| 1 | Baseline incompleta | Nessuna ottimizzazione può iniziare | Ripresa A/A |
| 2 | Circa 31 GiB liberi dopo esportazione [MISURA-SPLASH] `R-20261229-14-pause` su disco | Sopra la soglia di partenza (20 GiB), ma cache e spill ne usano; nessuna prova oltre 256K | Utente |
| 3 | Attese SSD non isolate | Può spostare il collo di bottiglia dalla GPU all'SSD e cambiare le priorità | Confronto cache da concordare, D-026 |
| 4 | Fork `origin` pubblico | Un push pubblicherebbe percorsi locali e note | Utente, D-015 |
| 5 | `.venv` condiviso fra worktree, senza requisiti di sviluppo | `make check` ve li installerebbe | Regola in [BASELINE.md](BASELINE.md), E-00-1 |

## Decisioni confermate dall’utente

- **D-017**: ragionamento come scheda 13, P1, Fase 3, con la misura anticipata alla Fase 0.
- **D-018**: esperti in streaming come scheda 14, P0, misura in Fase 0.

L'utente ha confermato D-007, D-011, D-012, D-014, D-015 e D-016 il 28 dicembre 2026. Testo in [DECISIONI.md](DECISIONI.md).

## Punto di ritorno

Nessuna promozione avvenuta. Il ritorno è il commit `9b9c018a`.

## Ultima sessione

29 dicembre 2026 · E-14-9 in bozza. Runner verificato staticamente, adattamento da concordare. D-027 sposta lo storico in `$ART/documentazione/STATUS.md`. Nessun nuovo carico.
