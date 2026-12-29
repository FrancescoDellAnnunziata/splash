# 12 — Politiche adattive

| Voce | Valore |
| --- | --- |
| Stato | 🔵 In analisi |
| Priorità · Fase | P1 · 3–7 |
| Livello di correttezza | Quello delle schede che governa |
| Dipende da | Almeno una scheda 🟢 |
| Riferimenti verificati | Splash `9b9c018a`, AIS `2bdad83cf` |

Etichette, soglie e gradini: [manuale](../AIS_SPLASH_OPERATIVITA.md).

## Obiettivo

Attivare ogni ottimizzazione solo dove conviene, secondo modello, contesto e memoria, **senza interruttori per l'utente**.

## In AIS [STORICO-AIS]

- `AisRuntimeCaps` (`AIS:ais/src/ais_runtime_caps.hpp:39`) descrive il modello per capacità: ricorrente, ibrido, MoE, finestra scorrevole.
- La policy (`AIS:ais/src/ais_omni_policy.hpp:52`) ne ricava decine di variabili d'ambiente, per esempio spegnendo maschere e compattazione sugli ibridi.
- Funziona e ha evitato regressioni, ma il numero di combinazioni ha reso difficile capire quale configurazione fosse in prova.
- Lezione sulla qualità: una soglia globale non è neutra. Con bersaglio 0,85 si perdono 24 punti; a 0,95 ne restano −4,2; a 0,99 la selezione si spegne da sola.

## In Splash oggi [CODICE]

| Che cosa si adatta | Come | Dove |
| --- | --- | --- |
| Percorsi per modello | Proprietà del layout, non nomi | `runtime/model/Qwen4Exp.hpp`, `ModelCapabilities` |
| Kernel | Costo misurato all'avvio e in servizio | `runtime/ops/ExecutionPlans.cpp` |
| Righe speculative | Accettazione e costo osservati | Scheda 10 |
| Memoria | Piano, registro, governatore | `runtime/engine/MemoryGovernor.cpp` |
| Quota degli esperti | Cresce e cede con l'host | `docs/internals.md`, «Expert store and regrowth» |
| Prompt accanto alla generazione | Budget di pausa | `runtime/engine/Scheduler.cpp` |

Il disegno è già adattivo. Questa scheda **non crea un nuovo gestore**: raccoglie le condizioni d'uso delle ottimizzazioni validate e le esprime con i meccanismi esistenti.

## Regole di progetto

1. **Capacità, mai nomi**: una condizione si scrive su una proprietà del layout.
2. **Prima una regola fissa**; uno stimatore solo se un A/B lo mostra migliore.
3. **Una decisione, un proprietario**: la memoria al registro, le righe al modello di costo.
4. **Isteresi**: chi si spegne sotto pressione non si riaccende al primo campione buono.
5. **Spiegabile**: `/status` dice che cosa è attivo e perché.
6. **Spegnimento sicuro**: rinunciare a un'ottimizzazione riporta al percorso ordinario senza perdere stato.
7. Le approssimazioni (L2) non si attivano mai da sole: richiedono il consenso dell'utente.

## Tabella delle condizioni

Si riempie solo con risultati **[MISURA-SPLASH]**.

| Scheda | Si attiva se | Si spegne se | Prova |
| --- | --- | --- | --- |
| — | Nessuna condizione validata | — | — |

## Varianti, in ordine

| Variante | Idea | Rischio |
| --- | --- | --- |
| POL-0 | Raccogliere da ogni fase le regioni in cui un'ottimizzazione perde | Nessuno |
| POL-A | Condizione fissa per ciascuna scheda 🟢, nel suo stesso commit | Basso |
| POL-B | Interazioni a coppie fra ottimizzazioni attive insieme | Medio |

## Invarianti e DFlash2

Una politica può cambiare fra due richieste, non a metà di un comando. Se cambia ciò che uno stato contiene, cambia anche la sua identità in cache: due configurazioni non condividono stati incompatibili.

## Generalizzazione

È il cuore della scheda: una condizione è accettabile solo se resta sensata per una famiglia mai provata. Il valore predefinito per l'ignoto è il percorso ordinario.

## Misure

- **Workload**: tutti i pertinenti, più W15 e W13.
- **Metriche primarie**: **peggior caso** rispetto alla baseline, non la media; numero di cambi di politica per sessione.

## Accettazione e abbandono

- **Accettazione**: nessun workload peggiora oltre il 3%; almeno uno supera la soglia di beneficio; il motivo della scelta è visibile in `/status`.
- **Abbandono**: una regola fissa semplice fa altrettanto bene dello stimatore → resta la regola fissa.

**Rollback**: insieme alla scheda governata.

## Esperimenti

| ID | Scopo | Stato | Rapporto |
| --- | --- | --- | --- |
| E-12-0 | POL-0, si aggiorna a fine di ogni fase | In attesa di dati | — |
