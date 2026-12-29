# Roadmap

Fasi, dipendenze e criteri di passaggio. Lo stato corrente è in [STATUS.md](STATUS.md); soglie e gradini G0–G6 in [AIS_SPLASH_OPERATIVITA.md](AIS_SPLASH_OPERATIVITA.md) §7 e §10.

L'ordine e le priorità sono quelli approvati nella roadmap iniziale, più le schede 13 e 14, confermate con D-017 e D-018. L'inventario completo di AIS è in [COPERTURA_AIS.md](COPERTURA_AIS.md). La verifica del codice ha cambiato **il contenuto** di alcune schede, non la sequenza: le correzioni sono nel §4 e in [DECISIONI.md](DECISIONI.md).

## 1. Obiettivo

Ridurre il tempo reale di lavoro con Qwen4-35B-A3B e DFlash2 su questo Mac, soprattutto nelle sessioni a più turni e di programmazione, senza perdere correttezza. Un intervento entra in Splash se è misurabile, reversibile, generalizzabile per capacità e coerente con l'architettura nativa. Dimostrare che Splash copre già un'idea AIS è un risultato valido.

**Ordine di analisi del 29 dicembre 2026** · 14 esperti → 05 micro-prefill e MoE → 13 ragionamento → 04 e 07 relevance Metal, QSA e Hotset → 10 DFlash2. Applicare [D-026](DECISIONI.md) e partire dal confronto della cache (`R-20261229-14-progetto`). Restano invariati i prerequisiti per sviluppo e promozione. Recuperare W02 e W03 prima di chiudere la Fase 0.

## 2. Matrice

| # | Ottimizzazione | Priorità | Complessità | Fase | Dipende da | Prima domanda |
| ---: | --- | --- | --- | ---: | --- | --- |
| 01 | [LIVE](optimizations/01_live.md) | P0 | Alta | 1 | Fase 0 | Quanto costa davvero passare da un turno al successivo? |
| 02 | [Delta reuse](optimizations/02_delta_reuse.md) | P0 | Media | 1 | Fase 0 | Quanti token si ricalcolano pur avendo la KV? |
| 03 | [Checkpoint](optimizations/03_checkpoint.md) | P0 | Media | 2 | 02 | Dove servirebbe uno stato che non c'è? |
| 04 | [Relevance Metal](optimizations/04_relevance_metal.md) | P1 | Molto alta | 4 | 09, 10 | La selezione QSA basta come segnale? |
| 05 | [Micro-prefill](optimizations/05_micro_prefill.md) | P2 | Molto alta | 5 | 04, 09 | Un modello ibrido tollera righe saltate? |
| 06 | [Buffer scout](optimizations/06_scout_buffers.md) | P2 | Media | 5 | 05 | Il confine largo entra in memoria? |
| 07 | [Hotset](optimizations/07_hotset.md) | P2 | Alta | 4 | 04 | Che cosa aggiunge alla QSA: candidati, residenza, span? |
| 08 | [Compact KV](optimizations/08_compact_kv.md) | P3 | Estrema | 6 | 07 | NVFP4 non basta già? |
| 09 | [Span esatte](optimizations/09_exact_spans.md) | P0 | Media | 2 | Fase 0 | Quali contratti deve rispettare ogni riduzione? |
| 10 | [DFlash2](optimizations/10_dflash2.md) | P0 | Alta | 3 | Fase 0 | Le scelte misurate sono giuste su M4? |
| 11 | [Coding agent](optimizations/11_coding_agent.md) | P1 | Alta | 3 | 01–03, 09 | Dove si perde tempo in una sessione reale? |
| 12 | [Politiche adattive](optimizations/12_adaptive_policy.md) | P1 | Alta | 3–7 | Tutte | Quale regola manca, non quale opzione |
| 13 | [Ragionamento](optimizations/13_thinking.md) | P1 | Media | 3 | 10 | Da che punto il ragionamento non cambia più la risposta? |
| 14 | [Esperti in streaming](optimizations/14_expert_streaming.md) | P0 | Bassa | 0–1 | Fase 0 | Quanti esperti restano in RAM, e quanto costa ciascuno che manca? |

## 3. Dipendenze

```text
            Fase 0: baseline, rumore, margini
                          │
          ┌───────────────┼────────────────┐
          ▼               ▼                ▼
     01 LIVE         09 Span esatte   10 DFlash2
     02 Delta             │                │
          │               │                │
          ▼               │                │
     03 Checkpoint        │                │
          └───────► 11 Coding agent ◄──────┘
                          │
                          ▼
              04 Relevance ──► 07 Hotset ──► 08 Compact KV
                          │
                          ▼
              05 Micro-prefill ──► 06 Buffer scout

     12 Politiche adattive: raccoglie regole da ogni fase
     13 Ragionamento: misura in Fase 0, varianti in Fase 3 dopo 10
     14 Esperti in streaming: misura in Fase 0, fissa la memoria di tutti i confronti
```

## 4. Correzioni emerse dalla verifica del codice

| Tema | Roadmap iniziale | Dopo la verifica | Decisione |
| --- | --- | --- | --- |
| LIVE | Eliminare i `memcpy` di `saveReply` | È un ripiego raro; la cattura ordinaria è già sulla GPU. Il margine sta in codec, ripristino, anelli del draft e replay residuo | D-004 |
| Identità | Continuazione «esatta» | Splash stesso non è bit-identico fra ripresa e prefill a freddo: si usa l'oracolo | D-005 |
| Checkpoint per tool call e system prompt | Da trasferire | Già presenti: riserva alla prima chiamata, testa condivisa e persistente | D-008 |
| Lookup adattivo | Da trasferire | Già presente, con accettazione appresa e coordinato con grammatica e draft | D-010 |
| Indici QSA diretti | Da confrontare | Già nel disegno nativo | D-009 |
| Relevance | Nuova riduzione nei kernel | Prima si prova la maschera QSA, che esiste già | D-011 |
| Micro-prefill | K4/K8 | Confine largo 8.192 valori per token, 30 strati ricorrenti su 40, coda esatta di 2.048 token per il draft. Il riuso perso si può recuperare con un ricalcolo esatto a riposo | D-012 |
| Esperti in streaming | Assente | Meccanismo già completo in Splash; manca la taratura per 32 GiB | D-018 |

## 5. Fasi

Ogni fase richiede un'autorizzazione propria e si chiude con STATUS aggiornato e una fermata.

### Fase 0 — Baseline e osservabilità

**Ingresso**: questa documentazione e l'autorizzazione dell'utente.

**Lavoro**: worktree pulito, build verificata, guardiano, piano di memoria, rumore A/A, baseline, margini. Procedura in [BASELINE.md](BASELINE.md) §6. Nessuna modifica ai sorgenti.

**Uscita**:

- binario identificato e conservato;
- `<M>` ed `<E>` fissati, con il costo degli esperti mancanti (E-14-0);
- rumore ≤ 5% su W01, W02 e W03;
- tabelle §8.1–8.3 compilate con rapporti;
- per ogni scheda, un giudizio: procedere, chiudere come già coperta, approfondire.

**Abbandono**: se la macchina non regge il profilo senza eventi termici o di memoria, si riduce il modello o il contesto con l'utente prima di qualunque ottimizzazione.

### Fase 1 — LIVE e delta reuse

**Ingresso**: margini di 01 e 02 noti.

**Lavoro**: scomporre il TTFT di un turno append-only; scegliere una sola variante; prototipo; correttezza L1; confronto DFlash2.

**Uscita**: continuazione più economica validata, oppure prova che il costo residuo è sotto soglia.

### Fase 2 — Checkpoint e span esatte

**Ingresso**: distribuzione dei token ricalcolati dopo un edit.

**Lavoro**: confini su inizio messaggio invece che su multipli fissi, a parità di numero di stati; contratto e suite di copia esatta (09).

**Uscita**: meno replay senza rallentare il primo turno e con footprint entro +3%; suite 09 utilizzabile come cancello per le fasi 4–6.

### Fase 3 — Coding agent, DFlash2 e ragionamento

**Ingresso**: Fasi 1 e 2 chiuse, in positivo o in negativo.

**Lavoro**: accettazione e costo per riga su M4 nelle diverse classi di testo; sessioni agentiche complete; livello e tetto del ragionamento per classe di compito (scheda 13); regole mancanti individuate dalle misure.

**Uscita**: tempo di completamento dei compiti ridotto di almeno il 10%, oppure mappa dei limiti.

### Fase 4 — Relevance e hotset

**Ingresso**: suite 09, baseline W14, quota GPU di punteggio e selezione QSA.

**Lavoro**: cattura diagnostica delle maschere QSA fuori dalle misure; confronto con una rilevanza di riferimento; eventuale preselezione dei blocchi.

**Uscita**: beneficio aggiuntivo rispetto alla QSA, altrimenti chiusura di 04 come consumatore e di 07.

### Fase 5 — Micro-prefill e buffer

**Ingresso**: segnale di 04 validato, suite 09, consenso esplicito a una variante approssimata.

**Lavoro**: prima l'osservazione, senza tagliare; poi un prototipo spento per definizione, su un perimetro stretto.

**Uscita**: prefill −10% netto con qualità non inferiore, oppure chiusura.

### Fase 6 — Memoria lunga e Compact KV

**Ingresso**: prova che la KV residente è il limite, dopo aver misurato NVFP4 e spill.

**Uscita**: almeno 1 GiB risparmiato senza errori di stato, oppure chiusura.

### Fase 7 — Generalizzazione

**Ingresso**: almeno un'ottimizzazione 🟢.

**Lavoro**: stesse prove su altre famiglie supportate e disponibili localmente. I modelli mancanti si scaricano solo con autorizzazione. Selezione per capacità del layout, mai per nome.

**Uscita**: perimetro di validità scritto nella scheda; eventuale proposta upstream decisa dall'utente, senza questa cartella.

## 6. Generalizzazione per capacità

| Capacità | Famiglie di esempio | Schede interessate |
| --- | --- | --- |
| Strati ricorrenti GDN | Qwen3.6, Qwen3.8, Qwen4 | 01, 02, 03, 05 |
| Stato di sola convoluzione | Inkling 2 | 01, 02, 03 |
| Finestre scorrevoli | Muse Glimmer, Inkling 2, Flint | 02, 03, 08 |
| Selezione sparsa a blocchi | Qwen4-35B-A3B, Qwen3.8-Flash-Next | 04, 07, 08 |
| Strati che leggono tutta la KV | Muse Glimmer, Flint, Qwen3.6, Qwen3.8 | 04, 07: l'hotset non si sovrappone a nulla, ma sugli ibridi il precedente AIS è negativo |
| MoE, residente o in streaming | Qwen3.6-35B, Qwen4, Inkling 2 | 05, 10, 12, 14 |

## 7. Escluso finché non emergono prove nuove

1. Rimozione fisica di token su Qwen4.
2. Micro-prefill automatico su testo libero.
3. Deduplicazione libera della conversazione.
4. Eliminazione dei vecchi file dal contesto.
5. Checkpoint fissi a N−28 o N−512.
6. Hotset come secondo filtro di lettura sopra la QSA. Restano aperti preselezione e residenza: scheda [07](optimizations/07_hotset.md).
7. Un secondo motore speculativo MTP.
8. Copie host dello scout come requisito.
9. Riduzione automatica dei ruoli.
10. Tagli del ragionamento basati solo sulla relevance. Restano aperti livello, tetto e verifica con nuovo tentativo: scheda [13](optimizations/13_thinking.md).

Motivi e condizioni di riapertura in [ESPERIMENTI_SCARTATI.md](ESPERIMENTI_SCARTATI.md).
