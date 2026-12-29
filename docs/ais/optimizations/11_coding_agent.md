# 11 — Ottimizzazioni per agenti di programmazione

| Voce | Valore |
| --- | --- |
| Stato | 🔵 In analisi |
| Priorità · Fase | P1 · 3 |
| Livello di correttezza | L1, più la suite 09 |
| Dipende da | 01, 02, 03, 09, 10 |
| Riferimenti verificati | Splash `9b9c018a`, AIS `2bdad83cf` |

Etichette, soglie e gradini: [manuale](../AIS_SPLASH_OPERATIVITA.md).

## Obiettivo

Ridurre il tempo per completare un compito di programmazione, non quello di una singola risposta. È la scheda che somma le altre: **non introduce una modalità speciale**, individua quale costo domina una sessione reale.

## In AIS [STORICO-AIS]

- Sessioni Cline: denso −30% in 13 turni, MoE −24% in 16, 9B −37% in 16.
- Ingredienti: riuso fra turni, protezione delle span, hotset che si allarga nelle fasi di edit, decodifica n-gram, classi di richiesta riconosciute dal testo (`AIS:ais/src/ais_agent.hpp:61`).
- Chiusi: riduzione dei ruoli, selezione dei moduli, eliminazione dei vecchi file. Il controllo del ragionamento ha una scheda propria, la [13](13_thinking.md).
- La versione Qwen4 è qualificata solo entro il perimetro M0 da 4K e senza ragionamento.

- **Ordine per stabilità**: parti ferme in testa, parte in lavorazione in fondo. Denso da 8B, documento da 31K: un edit nella stessa parte passa da 188 a 48 s; 105 risposte corrette contro 108 su 120 (−2,5 punti, IC −7,9…+2,9). Realizzato nell'editor di documenti; nell'agente non ha cambiato nulla, perché la conversazione cresce già in coda.
- **Avviso sui file superati**, una nota quando un file già letto viene riscritto: +3,0 punti, IC −0,4…+6,3. Facoltativo.
- Una risposta rimandata dal client senza il blocco di ragionamento, anche vuoto, si ricalcola: 8,6% del tempo di una sessione Cline sul 9B.

## In Splash oggi [CODICE]

| Bisogno | Già presente | Dove |
| --- | --- | --- |
| Riuso fra turni | Stati, KV, token generati esatti | Schede 01 e 02 |
| Sistema e strumenti condivisi | Testa, anche dopo un riavvio con `--persistent-cache` | `runtime/engine/Engine.cpp:790` |
| Client che riscrive la tool call | Riserva prima della prima chiamata | `runtime/engine/Engine.cpp:1637` (`followCall`) |
| Copia di codice esistente | Lookup | `runtime/model/LookupProposals.hpp` |
| Argomenti validi | Grammatica e token forzati | `server/constraints.py` |
| Generazione e prompt contemporanei | `--decode-gap`, `--decode-share` | `runtime/engine/Scheduler.cpp` |

Il riconoscimento del client dal testo, comune in AIS, qui è vietato: il motore non nomina client e una regola deve valere per tutti.

## Dove può restare un margine

1. **Seconda e successive tool call**: la riserva copre solo la prima (scheda 03).
2. **Ragionamento scartato dal client**: ogni turno riparte dal punto di replay e rilegge la risposta. Si può forse evitare con la configurazione del client, prima che con il codice.
3. **Parti variabili in testa al prompt**: data, elenco dei file, stato git.
4. **Turni con pochi token generati**: domina il prefill del risultato dello strumento, quindi la GPU o l'SSD, non la cache.
5. **Esperti in streaming**: alternare prompt e generazione può svuotare la cache degli esperti.

[IPOTESI] La voce 4 domina. Se è vero, il guadagno deve venire dal prefill, non dalla gestione della sessione.

## Varianti, in ordine

| Variante | Idea | Rischio |
| --- | --- | --- |
| AG-0 | Sessione registrata e riproducibile; tempo diviso in prefill, ripresa, decode, attesa | Nessuno |
| AG-A | Configurazione consigliata: `--persistent-cache`, `--cache-history-spacing`, invio del ragionamento | Basso: solo opzioni esistenti |
| AG-B | Estendere la riserva alle chiamate successive, se AG-0 ne mostra il costo | Medio; va nella scheda 03 |
| AG-D | Ordine per stabilità nel prompt, per i client che rimandano un documento intero | Nessun codice nel motore; cambia ciò che il modello legge, quindi si prova la qualità |
| AG-C | Combinazione delle varianti validate nelle altre schede | Alto: interazioni |

### Sessione di riferimento

- Progetto sintetico creato per la prova, mai codice o conversazioni private.
- 12–16 turni: lettura di tre file, ricerca, due edit, un test fallito, correzione, test riuscito, riepilogo.
- **Riproduzione a copione**: i messaggi dell'utente e i risultati degli strumenti sono fissi. Una sessione libera diverge e non si confronta.
- Nessun comando generato dal modello viene eseguito nella riproduzione.

`make test-agent-real` esercita client veri: usa i programmi installati sul Mac, può creare un profilo in quello di Hermes [UPSTREAM] ed esegue comandi generati nel proprio spazio di prova. Richiede un'**autorizzazione separata** e serve come controllo finale, non come misura.

## Invarianti e DFlash2

Pannello della scheda [10](10_dflash2.md) su W07 e W08. Nelle chiamate brevi il draft lavora poco: si riporta il tempo, non solo l'accettazione.

## Generalizzazione

Le misure valgono per questo client e questo copione. Una regola entra solo se migliora almeno due copioni di forma diversa, per esempio pochi file grandi e molti file piccoli.

## Misure

- **Workload**: W08, W07, W02, più la sessione di riferimento.
- **Metriche primarie**: tempo totale della sessione; quota di prefill, ripresa, decode; edit corretti.
- **Contatori**: `usage` per turno, `cache.reuse_ends`, `metrics.ttft_parts_ms`.

## Accettazione e abbandono

- **Accettazione**: tempo di sessione −10% o più; suite 09 senza errori introdotti; zero contaminazioni fra due sessioni alternate.
- **Abbandono**: nessun singolo costo eliminabile sopra il 10% → si chiude con la guida di configurazione AG-A.

**Rollback**: opzioni per AG-A; revert per il resto.

## Esperimenti

[MISURA-SPLASH] `R-20261228-00-prefissi` • Per i tool controllare anche i valori testuali degli argomenti, oltre alla forma JSON.

[MISURA-SPLASH] `R-20261228-00-correttezza` • W08 simulato, due chiamate distinte con somma corretta 3/3. Nessun client reale avviato.

| ID | Scopo | Stato | Rapporto |
| --- | --- | --- | --- |
| E-11-0 | AG-0 | Da eseguire, Fase 3 | — |
