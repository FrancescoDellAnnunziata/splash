# Esperimenti scartati

Registro dei risultati negativi. Si consulta **prima** di iniziare una variante. Regole: [AIS_SPLASH_OPERATIVITA.md](AIS_SPLASH_OPERATIVITA.md) §14.

- Le voci della sezione 2 sono **[STORICO-AIS]**: provano che un'idea non ha funzionato *in AIS*. Orientano, ma non chiudono la stessa idea in Splash.
- Riaprire una voce richiede che la condizione sia soddisfatta e una decisione D-NNN.

## 1. Esperimenti in Splash

| Esperimento | Data | Esito | Prova | Riapertura |
| --- | --- | --- | --- | --- |
| — | — | Nessun esperimento Splash concluso | — | — |

**Prova annullata, senza esito.** Il 28 dicembre 2026 una sessione precedente ha introdotto e poi annullato una variabile `SPLASH_LIVE_PREFILL` che azzerava i checkpoint di prefill. I sorgenti sono tornati puliti; il binario no (D-006). Non esistono misure: non è né un risultato positivo né uno negativo.

**Idee chiuse prima di sperimentare perché già coperte** (D-008, D-009, D-010): checkpoint prima della prima tool call, stato di system prompt e strumenti, indici QSA diretti, lookup adattivo sul testo.

## 2. Linee chiuse in AIS

### 2.1 Direttamente su Qwen4-35B-A3B

Fonti: `AIS:ais/q435/RISULTATI.md`, `AIS:ais/q435/FASE5.md`, `AIS:ais/q435/DA-PROVARE.md`.

| Idea | Che cosa è successo | Scheda | Condizione di riapertura in Splash |
| --- | --- | ---: | --- |
| Deduplicazione libera della conversazione | Scartata: rischio di togliere informazione | 09, 11 | Contratto della scheda 09 e guadagno ≥ 10% di sessione |
| Checkpoint a N−28, N−512, adattivo storico | Primo turno o memoria oltre soglia | 03 | Uno stato in cache costa molto meno che in AIS e la cattura è sulla GPU: misurare il costo del primo turno |
| Checkpoint a 7.582 token | 107,98 → 33,62 s ma footprint +9,8%, una coppia | 03 | Equivalente già presente in Splash |
| Hotset su generazioni brevi | Soglia non raggiunta, ma la prova non è conclusiva: contesti fino a 1.600 token e maschera ignorata dalla QSA | 07 | Aperta: HOT-B e HOT-C, dopo la misura del margine |
| Scout senza taglio utile | Circa 520 ms persi | 05 | Stima delle righe protette prima dello scout |
| MTP di serie | Peggiora il TTFT; 40,6 token/s solo su JSON prevedibile | 10 | Nessuna: D-010 |
| Soglia BF16 da 4 a 3 righe | Scartata | 10 | Splash sceglie i kernel con i propri costi misurati |
| Riduzione dei ruoli, selezione dei moduli | Scartate | 11 | Oracolo indipendente dei compiti |
| Taglio del ragionamento per sorpresa, heavy hitter o entrambi | Tre casi, una replica: 2/3, 2/3 e 3/3 contro 3/3 del ragionamento intero; il taglio combinato non superava la soglia di tempo | 13 | Curva di THINK-0 con una coda inutile ampia, poi almeno 200 compiti |
| KV Q8 | Risparmio sotto 1 GiB | 08 | Splash usa già INT8 |

### 2.2 Ibridi e MoE

Particolarmente istruttive: Qwen4 è ibrido **e** MoE.

| Idea | Che cosa è successo | Scheda | Condizione di riapertura |
| --- | --- | ---: | --- |
| Stadi progressivi di taglio su ibridi | Solo uno strato su quattro alimenta la relevance. Qwen3.5-9B, 12 fatti: solo scout 12/12; quattro stadi 9/12 e 11/12; uno stadio 7/12 | 04, 05 | Un segnale migliore della relevance d'attenzione, validato su fatti depositati in turni precedenti |
| Hotset di decode su ibrido | I valori +4% a 8K e −10% a 24K erano misurati con una maschera inerte. Resa attiva: 92 contro 100 su 104 domande, nessun guadagno di tempo | 07 | Contesto ≥ 32K, quota misurata di lettura KV e nessuna perdita di risposte |
| Micro-prefill come scelta a freddo su ibridi | 75,6 s contro 52,3 su dodici domande ravvicinate; ora AIS parte esatto | 05 | Pause osservate che coprano il completamento |
| Blocchi di ragionamento vuoti aggiunti alla storia per favorire il riuso | Edit di file vecchi 2/8 contro 4/8 | 02, 11 | Nessuna: cambia ciò che il modello legge |
| Maschera di rilevanza, compattazione generale su ibridi | Disattivate dalla policy (`AIS:ais/src/ais_omni_policy.hpp:125`) | 08 | Prova di correttezza del test KV |
| MTP a 2–3 token, 9B | TPOT +22% / +60% | 10 | Nessuna |
| MTP senza adattamento, 9B | −1,6%: sotto soglia | 10 | Nessuna |
| Speculazione su output agentico | Tetto stimato 3,7–7,6% | 10, 11 | Misurare l'accettazione reale di DFlash2: motore diverso |
| Cache esperti da 2 GiB, 8 lettori SSD | Regressiva; +1,23% | 14 | Splash ha un proprio store; si misura la sua dimensione, non il meccanismo |

### 2.3 Selezione e copia esatta

| Idea | Che cosa è successo | Scheda | Condizione di riapertura |
| --- | --- | ---: | --- |
| Proteggere solo gli span recenti | Edit di file vecchi 2/8 contro 7/8 | 09 | Nessuna: è un vincolo |
| Documentazione degli strumenti potabile | Persi 8 edit su 46 nel modo agente | 09 | Nessuna: è un vincolo |
| Deduplicazione fra segmenti | Rompe il riuso su M-RoPE | 02 | Nessuna |
| Hotset in richieste esatte | Chiuso | 07, 09 | Nessuna |
| Hotset nel prefill delta | Chiuso | 02, 07 | Segnale nuovo |
| Hotset a piramide, pavimento 0,05 | Chiusi | 07 | Nessuna |
| Rimozione dalla KV dei token di ragionamento durante la generazione | Il ragionamento non terminava: 0/3 contro 2/3, pur con decode più veloce del 55% | 13 | Nessuna |

### 2.4 Ragionamento

Fonte principale `AIS:ais/docs/architecture/lightindexer.md`; scheda [13](optimizations/13_thinking.md).

| Idea | Che cosa è successo | Condizione di riapertura in Splash |
| --- | --- | --- |
| Taglio automatico come predefinito sui Qwen che ragionano | 120 compiti: 9B 104 contro 111, 1,7B 19 contro 31; 2,7 e 1,8 volte più veloce. Reso facoltativo | THINK-D, solo se batte un tetto fisso |
| Instradamento con la probabilità semplice della risposta | 90 contro 104 su 200: la probabilità satura | Un verificatore tarato; quello perturbato ha dato 103 contro 104, −17% token, ma su un solo modello e non sugli ibridi |
| Fermare le catene che guardano troppo la domanda | −14% token con 2 risposte corrette in meno su 60 | Nessuna |

### 2.5 Kernel, formato, struttura

| Idea | Che cosa è successo | Condizione di riapertura |
| --- | --- | --- |
| Shortlist per la testa del vocabolario | 2–8% di errori | Nessuna senza verifica esatta |
| Sparsità FFN, esperti deboli | Fino a 1,04×, o errori | Nuova evidenza |
| Salto di FFN, profondità variabile | Chiusi | Nuova evidenza |
| Ri-quantizzazione al caricamento | Chiusa | Splash prepara i pesi da sé |
| KV Q8 come predefinita | Prefill circa +7%, replay +21,6% | Motore diverso: Splash usa già INT8 |
| Kernel K-quant per batch piccoli, fusioni di dispatch | Sotto soglia | Profilo Splash che li indichi |
| Riordino del ciclo di decode | Sotto soglia | Nessuna |
| Costo fisso per turno | 0–0,3%: nulla da recuperare | Da rimisurare in Splash, scheda 01 |

### 2.6 Vista, archivio, composizione, testo

Aggiunte il 28 dicembre 2026 dal confronto con l'inventario completo ([COPERTURA_AIS.md](COPERTURA_AIS.md)).

| Idea | Che cosa è successo | Condizione di riapertura |
| --- | --- | --- |
| Vista a interruttori: spegnere parti del contesto con una maschera | Denso da 8B: −56% di tempo, −3,8 punti (IC −10,3…+2,6). **Rifiutata sugli ibridi**: lo stato ricorrente non si può mascherare. Una parte spenta traspare ancora nel 30% delle risposte | Nessuna su Qwen4 |
| Unità del progetto con KV propria, montate senza prefill | Fuori criterio: −26 punti sulle domande fra unità, −16 dopo un edit; ibridi esclusi per costruzione | Nessuna su Qwen4 |
| Selettore della KV a pagine | Con bersaglio 0,85 perde 24 punti; a 0,99 si spegne da solo. Pagine e gruppi di span: mai qualificati su ibridi | Su Qwen4 c'è la QSA; famiglie dense, Fase 7 |
| Scelta automatica del percorso da segnali del documento | AUC 0,63–0,72 sui documenti: nessuna regola promossa | Segnale nuovo |
| Archivio KV compresso con perdita | Entro criterio, ma solo per risparmiare disco | Splash ha già NVFP4 |
| Minificazione di JSON e codice nei messaggi | Riscriveva i risultati degli strumenti: edit esatti 5/8, tornati a 7/8 senza | Nessuna |
| Prefill anticipato dei file aperti | La KV del file dipende dal testo che lo precede: non si può riusare | Nessuna |
| Eviction durante il prefill | Ricade sul prefill pieno sui modelli a finestra; altrove 29,1 → 27,9 s | Nessuna |
| Punteggio di sorpresa senza normalizzazione | Rompe il recupero dei fatti | Nessuna |
| Cattura della relevance in un solo batch | Non toglieva il costo della cattura | Nessuna |
| Maschera attiva o tagli sui modelli con immagini | Hotset: −51 punti su Qwen2.5-VL | Un bisogno misurato di velocità con immagini |

## 3. Modello di voce

```text
| Idea in una frase | Che cosa è successo, con numeri ed etichetta | scheda | condizione verificabile |

E-NN-k — titolo
- Rapporto: R-AAAAMMGG-NN-slug
- Ipotesi e soglia dichiarate prima
- Risultato: mediana, rumore, verdetto
- Causa del fallimento, se nota; altrimenti «non nota»
- Che cosa insegna alle altre schede
- Riapertura: condizione misurabile, non «se avremo tempo»
```

## Diagnostica della baseline • JSON libero

[MISURA-SPLASH] `R-20261228-00-funzioni` • W09 senza vincolo di formato produce Markdown in 3/3 prove. Fallisce il criterio JSON puro. Riaprire come prova distinta se si valuta un vincolo di formato o una nuova configurazione. Il campione originale resta il riferimento. Nessuna variante del motore scartata.

## Copia breve a caldo e formato strutturato

[MISURA-SPLASH] `R-20261228-00-correttezza` • W07 fallisce al riuso anche con exact. I delimitatori nel prompt perdono gli spazi iniziali. Non riproporre queste varianti come risolutive senza nuove prove byte per byte. Il campo JSON ha superato il singolo caso. Per W09 la condizione di riapertura è stata soddisfatta con schema rigoroso, mantenendo separato il risultato libero.

## Schema JSON come garanzia di copia

[MISURA-SPLASH] `R-20261228-00-prefissi` • Scartata la generalizzazione dal singolo W07. Anche il doppio JSON fallisce sulle forme Unicode decomposte. Riaprire come garanzia solo con confronto deterministico contro la fonte e casi avversi superati. Resta utile per la struttura.

## Metodo di acquisizione E-14-4

[MISURA-SPLASH] `R-20261229-14-descrittori` • Scartata la sequenza che attende il profiler prima di acquisire la mappa finale e salvare lo stdout. Per riprovare occorrono scrittura diretta del riferimento e conferma della seconda mappa prima della chiusura dei file. Scheda 14 aperta.

[MISURA-SPLASH] `R-20261229-14-sincronizzazione` • Condizione di riapertura soddisfatta con D-024 e metodo sincronizzato. Il giro E-14-4 resta invalido e il ritardo fisso resta escluso.

## Attribuzione dalla sola traccia esterna

[MISURA-SPLASH] `R-20261229-14-pause` • Esclusa la sottrazione degli intervalli GPU dalle letture come misura di attesa. Riesaminare solo se si distinguono spin, lavoro indipendente e dipendenze effettive per round. Il giro rimane invalido, la scheda aperta.
