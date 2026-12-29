# 05 — Micro-prefill nativo

| Voce | Valore |
| --- | --- |
| Stato | 🔵 In analisi |
| Priorità · Fase | P2 · 5 |
| Livello di correttezza | L2, approssimato; L0 a funzione spenta |
| Dipende da | 04, 09; consenso esplicito dell'utente alla variante approssimata |
| Riferimenti verificati | Splash `9b9c018a`, AIS `2bdad83cf` |

Etichette, soglie e gradini: [manuale](../AIS_SPLASH_OPERATIVITA.md).

## Obiettivo

Far attraversare gli strati superiori solo ai token utili, riducendo il primo prefill di un prompt lungo.

## In AIS [STORICO-AIS]

- Uno *scout* esegue i primi K strati, misura la relevance, elimina i token poco rilevanti e riprende con i superstiti (`AIS:ais/src/ais_snapkv_infer.hpp:489`).
- Primo turno −13…−20% sui densi; −29% su un MoE da 26B; 12/12 nelle prove di fatti.
- Su Qwen4: circa 520 ms persi quando non c'è nulla da tagliare; nessuna promozione.
- Sugli ibridi restano solo scout e ripresa: gli stadi progressivi perdono fatti.
- Dopo la risposta, a riposo, lo stato esatto viene **completato**: è ciò che salva i turni successivi (sotto).
- Sul fratello da 180B il micro-prefill è respinto per l'uso esatto: nessuna equivalenza dimostrata.
- Regola empirica: se lo scout copre almeno tre quarti degli strati, il costo è quello pieno.

## In Splash oggi [CODICE]

Nessuna riduzione approssimata. L'unico salto è esatto: `planOutputRows` (`runtime/model/QwenTarget.cpp:273`) evita FFN e uscita delle righe che nessuno legge nell'ultimo strato.

`addPrefill` (`runtime/model/Qwen4ExpTarget.cpp:198`) avanza per blocchi di 2.048 righe, oppure strato per strato quando gli esperti sono in streaming. **Nel secondo caso ogni strato si percorre già una volta per tutto il gruppo**: il punto naturale in cui inserire una selezione è fra due passate.

## Perché su Qwen4 è difficile

| Vincolo | Conseguenza |
| --- | --- |
| 30 strati ricorrenti su 40 | Un token saltato non entra negli stati superiori: l'effetto riguarda **tutte** le risposte successive, non solo l'attenzione |
| Confine largo 8.192 valori | Conservare gli hidden per 65.536 token costa 1 GiB in bf16, 2 in fp32 [CALCOLO] |
| Finestra DFlash2 | Le ultime 2.048 posizioni devono attraversare tutti gli strati catturati |
| KV condivisa per prefisso | Il risultato non rappresenta il prefisso: non può entrare nella cache comune, quindi **il turno successivo perde il riuso**, salvo un ricalcolo esatto a riposo |
| Posizioni | RoPE e blocchi QSA usano posizioni logiche: i superstiti le conservano |
| PLE allo strato 1 | Token contigui: eseguita prima del taglio, è salva |
| Esperti in streaming | Se domina la lettura da SSD, meno righe leggono comunque quasi tutti gli esperti: il guadagno può sparire |

Il quarto vincolo è decisivo quando i turni si susseguono senza pause: risparmiare sul primo prefill e perdere il riuso è una perdita netta. **Il perimetro sensato è il prompt lungo a domanda singola**, oppure la lettura di un documento con pause lunghe; non il coding agent, che non fa pause.

## Completamento esatto a riposo

Idea AIS assente dalla prima stesura di questa scheda: si risponde sul contesto ridotto, poi, mentre l'utente legge, si calcola il prefisso esatto e lo si mette in cache.

[STORICO-AIS] Qwen3.5-9B ibrido, tre conversazioni su documenti da 8K e 22K, dodici domande (`AIS:ais/src/ais_hyb_pace.hpp`, `AIS:ais/docs/architecture/lightindexer.md`):

| Pausa prima della domanda successiva | Tempo totale | Contro il riferimento, 313,5 s |
| --- | ---: | ---: |
| 0 s | 300,0 s | −4% |
| 30 s | 261,6 s | −17% |
| 90 s | 232,9 s | −26% |

- La prima domanda risparmia circa il 30%: 42 → 30 s a 8K, 124 → 84 s a 25K. Il completamento costa poi il 79% di un prefill: con lo 0,67 della parte ridotta, in tutto 1,46 volte il lavoro di un prefill esatto [CALCOLO].
- Senza pausa il completamento ricade sulla seconda domanda. In una prova a server nuovo: 75,6 s contro 52,3.
- Perciò AIS decide dalle pause osservate, e **senza osservazioni sceglie l'esatto**.

[IPOTESI] In Splash il completamento non richiederebbe codice nel motore: è un normale prefill esatto, inviato dal client con priorità `background`, che cede già alle richieste più importanti. Resta da scrivere solo la parte ridotta, che è quella difficile. Il costo in energia e calore è reale e va misurato.

## Varianti, in ordine

| Variante | Idea | Rischio |
| --- | --- | --- |
| MP-0 | Solo calcolo: tempo per strato a 8K e 32K, quota massima eliminabile | Nessuno |
| MP-1 | Osservazione: segnale e taglio simulato, output invariato; si misura quanti token protetti restano | Basso |
| MP-2 | Taglio **solo nell'attenzione**: i token attraversano GDN e MoE, ma i blocchi scartati escono dalle liste | Medio; su Qwen4 la QSA lo fa già, quindi probabilmente inutile |
| MP-3 | Salto di FFN e MoE negli strati alti per le righe scartate; mixer completo | Alto |
| MP-4 | Salto completo sopra K, come in AIS | Molto alto |

[IPOTESI] MP-3 è l'unica variante con un rapporto ragionevole fra rischio e margine: conserva stati ricorrenti e KV formalmente completi, pur con valori approssimati.

Vincoli comuni: ultime 2.048 posizioni esatte; span protetti della scheda [09](09_exact_spans.md) sempre calcolati; stima delle righe protette **prima** dello scout; stato e KV non pubblicati, oppure sotto una chiave di cache separata; mai automatico su testo libero.

## Invarianti e DFlash2

Il draft legge hidden catturati da strati precisi: con MP-3 le righe della finestra attraversano tutti gli strati ma gli stati precedenti possono già differire. Dopo il taglio si confronta comunque l'accettazione, perché il target ha visto un contesto diverso.

## Generalizzazione

I modelli senza strati ricorrenti, come Muse Glimmer, sono candidati migliori di Qwen4. Se MP-0 dà margine insufficiente su Qwen4, la scheda si sospende e si riconsidera in Fase 7 su un modello denso.

## Misure

- **Workload**: W14 a 8K, 16K, 32K con domanda finale; suite 09; fatti distribuiti a inizio, metà e fine; W02 per dimostrare il danno al riuso.
- **Metriche primarie**: TTFT; **tempo totale dei primi tre turni, con pause di 0, 30 e 90 s**; fatti recuperati.
- **Contatori**: `disk.weights_read_bytes`, `streamed_experts`.

## Accettazione e abbandono

- **G0**: margine teorico di MP-0 ≥ 20% del prefill, il doppio della soglia.
- **Accettazione**: TTFT −10% netto; nessun fatto perso rispetto alla baseline; suite 09 intatta; accettazione del draft entro il rumore.
- **Abbandono**: un solo errore di copia esatta introdotto; un fatto perso in modo ripetibile; margine sotto G0; perdita sui tre turni senza una regola che la eviti.

## Rischi

| Rischio | Contromisura |
| --- | --- |
| Qualità degradata in modo silenzioso | Suite dichiarate prima, confronto alla cieca fra A e B |
| Contaminazione della cache | Nessuna pubblicazione; test che cerca riusi |
| Picco di memoria | Gruppi limitati, non l'intero prompt |

**Rollback**: branch mai promosso senza consenso; revert.

## Esperimenti

| ID | Scopo | Stato | Rapporto |
| --- | --- | --- | --- |
| E-05-0 | MP-0, margine per strato | MP-0, limiti sulle righe e costo temporale aperto. Misura da eseguire | `R-20261229-05-moe` |
