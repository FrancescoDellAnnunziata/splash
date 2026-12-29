# 09 — Protezione delle span esatte

| Voce | Valore |
| --- | --- |
| Stato | 🔵 In analisi |
| Priorità · Fase | P0 · 2 |
| Livello di correttezza | L0 |
| Dipende da | Fase 0 |
| Riferimenti verificati | Splash `9b9c018a`, AIS `2bdad83cf` |

Etichette, soglie e gradini: [manuale](../AIS_SPLASH_OPERATIVITA.md).

## Obiettivo

Garantire che codice, tool call, JSON, percorsi e testo da copiare restino disponibili **interi** a qualunque ottimizzazione che riduca il contesto. È una scheda di correttezza: non promette velocità.

## In AIS [STORICO-AIS]

`ais_protected_span_mask` (`AIS:ais/src/ais_agent.hpp:108`) protegge blocchi di codice, righe indentate, regioni di file e risultati di strumenti, token di controllo, e per intero il primo messaggio di sistema. Lezioni pagate con errori reali:

| Errore osservato | Regola che ne deriva |
| --- | --- |
| Messaggio di sistema potabile: persi 8 edit su 46 | Istruzioni e definizioni degli strumenti sono sempre protette |
| Protetti solo gli span recenti: edit di file vecchi 2/8 contro 7/8 | **L'età non è un criterio** |
| File di 100 righe riscritto al 45% e al 17% | Una regione si conserva tutta o per niente |
| Deduplicazione con marcatori di controllo spezzati | Le righe sono atomiche |

`AIS:ais/src/ais_span_index.hpp` indicizza inoltre le ripetizioni esatte, con seme e lunghezza minima di 8 token.

## In Splash oggi [CODICE]

**Splash non elimina contesto, quindi oggi non c'è nulla da proteggere.** La selezione QSA appartiene al modello. Le garanzie esistenti riguardano la forma dell'output:

- grammatica e schemi per argomenti e JSON (`server/constraints.py`, `server/tool_schema.py`);
- `GeneratedTurns` (`server/replies.py:36`), che conserva i token esatti dei turni generati;
- il lookup, che propone copie ma lascia al target la verifica (`runtime/model/LookupProposals.hpp`).

La scheda serve quindi in due momenti: **subito, come suite di prove**; più avanti, come contratto per 05, 07 e 08.

## Varianti, in ordine

| Variante | Contenuto | Rischio |
| --- | --- | --- |
| SPAN-0 | Suite di copia esatta, con baseline su Splash non modificato | Nessuno |
| SPAN-A | Contratto: intervalli di token `[inizio, fine)` calcolati dal server, con classe di protezione | Basso: solo quando esiste un consumatore |

SPAN-A non si scrive finché una scheda che lo consuma non supera G0: un meccanismo senza consumatore è codice morto.

### Suite SPAN-0

Ogni caso ha un verificatore automatico e non richiede di eseguire ciò che il modello genera.

| Caso | Verifica |
| --- | --- |
| Riscrittura completa di un file da 100 e da 400 righe con una modifica | Righe attese uguali; diff limitato alla modifica |
| Edit di un file letto 1, 10 e 25 turni prima | Blocco di ricerca presente alla lettera nel file |
| Più file con sezioni quasi uguali | Modificato il file giusto |
| Percorsi, hash, UUID, URL in mezzo a testo | Uguaglianza byte per byte |
| Unicode, tabulazioni, spazi finali | Uguaglianza byte per byte |
| JSON con schema e senza | Valido e con i valori attesi |
| Tool call multiple in un turno | Nome, ordine e argomenti |
| Istruzioni contraddittorie in turni diversi | Vale l'ultima |
| Lookup che copia oltre il punto della modifica | La modifica è presente |

Lunghezze: 4K, 16K, 32K. La **baseline può contenere errori del modello**: il criterio non è zero errori, ma zero errori *introdotti*.

### Contratto SPAN-A

| Classe | Contenuto | Una riduzione può… |
| --- | --- | --- |
| Rigida | Sistema, definizioni di strumenti, token di controllo, ultimo messaggio utente, ultime 2.048 posizioni | Mai toccarla |
| Intera o assente | Regioni di file, risultati di strumenti, blocchi di codice, JSON | Trattarla solo come unità, e in assenza di certezza conservarla |
| Libera | Prosa | Ridurla, entro la propria scheda |

Se la struttura non si riconosce, tutto è rigido.

## Invarianti e DFlash2

La suite gira con il draft e il lookup attivi e, a parte, con `--verify-rows all`. Un errore presente solo con la speculazione è un difetto di correttezza da segnalare subito, non un limite del modello.

## Generalizzazione

I marcatori cambiano con il template. La classificazione deve nascere dalla struttura dei messaggi nel server, dove i ruoli sono noti, non da euristiche sui token come in AIS.

## Misure

Percentuale di casi esatti, per caso e lunghezza, su almeno tre ripetizioni; errori divisi in omissione, alterazione, file sbagliato.

## Accettazione e abbandono

- **SPAN-0**: suite deterministica, eseguibile sotto guardiano, con baseline archiviata. Vive in `$ART` finché non si decide di integrarla.
- **SPAN-A**: overhead non misurabile a consumatori spenti; nessun errore introdotto a consumatori accesi.
- **Abbandono**: SPAN-A decade se 05, 07 e 08 si chiudono. SPAN-0 resta comunque utile per 10 e 11.

## Esperimenti

[MISURA-SPLASH] `R-20261228-00-prefissi` • Aggiungere alla suite i prefissi parziali e i testi sintetici. Valutare validità e byte separatamente (D-021).

[MISURA-SPLASH] `R-20261228-00-correttezza` • Copia diretta W07 a caldo 0/3 con int8 e 0/3 con exact. Il campo JSON passa 7/7, su un solo testo. Conservare entrambe le forme per SPAN-0.

[MISURA-SPLASH] `R-20261228-00-funzioni` • W07 copia breve 3/3, W09 formato JSON puro 0/3 con contenuto corretto. SPAN-0 resta da eseguire.

| ID | Scopo | Stato | Rapporto |
| --- | --- | --- | --- |
| E-09-0 | SPAN-0 su Splash non modificato | Da eseguire, Fase 2 | — |
