# Decisioni

Registro cronologico. Una decisione non si cancella: si supera con una nuova che la cita.

**Origine**: *Utente* = richiesta o approvata esplicitamente. *Verifica* = fatto accertato nel codice, che corregge un'ipotesi. *Proposta* = scelta metodologica adottata in questa documentazione; l'utente può cambiarla.

| ID | Decisione | Origine | Stato |
| --- | --- | --- | --- |
| D-001 | Solo documentazione in questa fase | Utente | Eseguita |
| D-002 | Qwen4-35B-A3B con DFlash2 è il modello prioritario | Utente | In vigore |
| D-003 | Etichette di evidenza obbligatorie | Utente | In vigore |
| D-004 | LIVE si ridefinisce attorno al costo di ripresa | Verifica | In vigore |
| D-005 | La correttezza si giudica con l'oracolo, non con l'identità assoluta | Verifica | In vigore |
| D-006 | Il binario locale è escluso; baseline in un worktree | Verifica | In vigore |
| D-007 | Reversibilità con build A/B, non con opzioni permanenti | Proposta | Confermata dall'utente |
| D-008 | Checkpoint di tool call e system prompt non si trasferiscono | Verifica | In vigore |
| D-009 | Gli indici QSA diretti non si trasferiscono | Verifica | In vigore |
| D-010 | Un solo motore speculativo; lookup AIS non si trasferisce | Utente, verifica | In vigore |
| D-011 | Relevance: prima le maschere QSA, poi eventuali kernel | Proposta | Confermata dall'utente |
| D-012 | Micro-prefill con coda esatta e KV non condivisibile | Proposta | Confermata dall'utente |
| D-013 | Le soglie restano quelle della roadmap iniziale | Utente | In vigore |
| D-014 | Soglie del guardiano adattate a Splash | Proposta | Confermata dall'utente |
| D-015 | `docs/ais/` resta nel fork | Proposta | Confermata dall'utente |
| D-016 | Il margine si misura prima di scrivere codice | Proposta | Confermata dall'utente |
| D-017 | Il ragionamento diventa la scheda 13 | Proposta, su osservazione dell'utente | Confermata dall'utente |
| D-018 | Gli esperti in streaming diventano la scheda 14 | Proposta, su domanda dell'utente | Confermata dall'utente |
| D-019 | Memoria dei confronti | Verifica | In vigore |
| D-020 | Rinviare W02 e proseguire le misure indipendenti | Utente | In vigore |
| D-021 | Verificare separatamente struttura e fedeltà dei valori | Verifica | In vigore |
| D-022 | Distinguere lavoro host e attesa SSD | Verifica | In vigore |
| D-023 | Denominatori del decode e profili nativi | Verifica | In vigore |
| D-024 | Sincronizzare il secondo rilievo prima della chiusura | Utente, verifica | In vigore |
| D-025 | Limiti della traccia esterna | Verifica | In vigore |
| D-026 | Confronto diretto prima di altra profilazione | Utente | In vigore |

---

### D-001 — Solo documentazione in questa fase

28 dicembre 2026. È autorizzata soltanto la creazione e modifica di `docs/ais/`. Nessuna compilazione, inferenza o benchmark; nessuna modifica a sorgenti, configurazioni, binari, installazioni, pesi o repository AIS.

### D-002 — Modello prioritario

28 dicembre 2026. Pesi UD-Q4_K_M già installati, draft `incoai/Qwen4-35B-A3B-DFlash2`. Le ottimizzazioni devono essere generalizzabili quando possibile. AIS usava UD-Q3_K_XL: i confronti sono solo interni a Splash.

### D-003 — Etichette di evidenza

28 dicembre 2026. Risultati storici AIS, ipotesi e misure Splash non si mescolano mai. Regole nel §3 del manuale.

### D-004 — LIVE ridefinito

28 dicembre 2026. La roadmap iniziale puntava alle due copie host di `QwenStateStorage::saveReply`. Il codice mostra che quel percorso è un ripiego: la cattura ordinaria è codificata nel comando di decode a ogni pagina di 32 token. «Trasferire la proprietà invece di copiare» avrebbe quindi effetto solo sotto pressione di memoria. Il lavoro si sposta su ciò che resta: decodifica dei codici INT8, copia della finestra, ricostruzione degli anelli del draft, replay fino al confine, ammissione. Da misurare prima di progettare.

*Conseguenza*: le varianti della scheda 01 sono riordinate; tenere la lane fra due turni diventa la candidata principale.

### D-005 — Oracolo al posto dell'identità assoluta

28 dicembre 2026. In Splash uno stato ricorrente avanzato in decode differisce lievemente da quello di un prefill, e i codici INT8 aggiungono arrotondamento; upstream lo misura e lo limita. Si adottano i tre livelli L0, L1 e L2 del manuale, §11.

*Alternativa scartata*: pretendere logits identici, come nelle prove AIS su llama.cpp. Farebbe fallire anche Splash non modificato.

### D-006 — Binario locale escluso

28 dicembre 2026. `$SPLASH/build/splash` contiene `SPLASH_LIVE_PREFILL`, assente dai sorgenti. Una sessione precedente aveva consigliato di riusarlo: il consiglio è superato. La baseline nasce in `$BASE`, con build id verificato. Il binario contaminato non si cancella senza autorizzazione.

### D-007 — Reversibilità con build A/B

28 dicembre 2026, confermata dall'utente lo stesso giorno. Il progetto chiede modifiche reversibili; Splash rifiuta flag e casi speciali. Le due cose si conciliano così: branch e worktree separati per A e B, un solo commit per promozione, `git revert` come ritorno. Un'opzione sperimentale può esistere solo nel branch.

*Alternativa scartata*: variabili d'ambiente come in AIS. Moltiplicano gli stati da provare, e un residuo ha già contaminato un binario (D-006).

### D-008 — Checkpoint già coperti

28 dicembre 2026. Splash conserva una riserva prima della prima tool call (`Engine::followCall`) e lo stato alla fine di system prompt e strumenti, condivisibile e persistente. Resta aperto ciò che non copre: edit nel mezzo di una conversazione e chiamate successive alla prima.

### D-009 — Indici QSA diretti

28 dicembre 2026. Il miglioramento AIS del 27 dicembre sostituiva una maschera densa con indici. Splash usa già liste di blocchi. Il risultato AIS resta storico e non genera lavoro.

### D-010 — Un solo motore speculativo

28 dicembre 2026. DFlash2 è nativo e coordinato con lookup, grammatica e budget di verifica. MTP non si introduce. Dalla decodifica n-gram di AIS si conservano solo i casi di prova.

### D-011 — Relevance dalle maschere QSA

28 dicembre 2026, confermata dall'utente lo stesso giorno. Le maschere dei blocchi scelti sono già calcolate a ogni riga e strato. Prima di modificare i kernel di attenzione si verifica se la loro aggregazione concorda con una rilevanza di riferimento. La riduzione fusa nei kernel resta la seconda opzione, sensata soprattutto per le famiglie che leggono tutta la KV.

### D-012 — Vincoli del micro-prefill

28 dicembre 2026, confermata dall'utente lo stesso giorno. Tre vincoli dal codice: il draft richiede una finestra completa di 2.048 token; 30 strati su 40 sono ricorrenti; la KV ridotta non equivale al prefisso. Quindi: ultime 2.048 posizioni sempre esatte, KV ridotta mai pubblicata nella cache comune, funzione mai automatica su testo libero.

### D-013 — Soglie

28 dicembre 2026. Quelle della roadmap iniziale. Unica precisazione, già prevista lì: per interventi locali su un buffer si valuta il risparmio relativo, con la soglia del 10% usata da AIS per gli indici QSA.

### D-014 — Guardiano

28 dicembre 2026, confermata dall'utente lo stesso giorno. Rispetto ad AIS: margini di disco più ampi (20 GiB all'avvio, 12 in corsa, contro 11 e 10,25) perché Splash usa l'SSD per esperti, PLE, cache e spill; `fair` non ferma ma annulla il campione; campionamento ogni 0,5 s; durata massima dichiarata per carico.

### D-015 — Collocazione della documentazione

28 dicembre 2026, confermata dall'utente lo stesso giorno. `CONTRIBUTING.md` chiede di tenere fuori dai commit rapporti, percorsi locali e note sperimentali. La cartella è voluta dall'utente per il proprio fork: resta fuori da ogni proposta upstream. Il fork è pubblico: se e come farne commit o push lo decide l'utente. I risultati grezzi stanno in `$ART`.

### D-016 — Prima il margine

28 dicembre 2026, confermata dall'utente lo stesso giorno. Molte idee AIS risultano già coperte. Ogni scheda parte quindi dal gradino G0: si misura il costo eliminabile e, se è sotto soglia, si chiude senza codice.

### D-017 — Controllo del ragionamento

28 dicembre 2026, confermata dall'utente. L'utente ha notato che mancava. La roadmap iniziale elencava dodici ottimizzazioni senza questa, e la documentazione le ha seguite senza segnalare la lacuna. Inoltre due voci del registro degli scartati erano sbagliate: una attribuiva il taglio per sorpresa al micro-prefill, l'altra confondeva il taglio con la rimozione dalla KV, l'unica variante in cui il ragionamento non terminava. Entrambe corrette.

Si adotta la scheda 13, priorità P1, Fase 3, con la misura E-13-0 anticipata alla Fase 0. Si parte da ciò che Splash offre già, livello e tetto; un criterio adattivo si scrive solo se la curva correttezza/tetto mostra margine.

*Alternativa scartata*: portare subito heavy hitter e sorpresa. AIS li ha resi facoltativi perché perdono compiti, e su Qwen4 non ne ha promosso nessuno.

*Aggiornamento dello stesso giorno*: sul fratello da 180B il taglio non ha perso risposte (scheda 13). Rafforza l'interesse per la misura, non cambia l'ordine: prima la curva, poi eventualmente il codice.

### D-018 — Esperti in streaming e inventario completo

28 dicembre 2026, confermata dall'utente. L'utente ha chiesto se mancasse altro. Il confronto sistematico ha trovato sette lacune, elencate in [COPERTURA_AIS.md](COPERTURA_AIS.md), che da ora è il registro da aggiornare per primo.

Una sola merita una scheda nuova: la 14. Confermata P0, Fase 0–1, perché su 32 GiB la quota di esperti in RAM può pesare più di ogni altra ottimizzazione e determina `<E>`, usato in tutti i confronti. Non richiede codice: le leve AIS esistono già in Splash, manca la taratura su questo Mac.

*Alternativa scartata*: lasciarla dentro la scheda 12. Le politiche adattive raccolgono risultati, mentre qui serve una misura prima di tutto il resto.
*Conseguenze*: E-14-0 si aggiunge alla parte B della Fase 0, subito dopo il piano di memoria.

---

### D-019 — Memoria di confronto

[MISURA-SPLASH] `R-20261228-14-esperti` • 20G, esperti 10G, PLE 198M. A 12G le mediane divergono fra workload. Scelta prudente per la ripetibilità, ottimo globale non misurato.

### D-020 — Ripresa senza W02

Su indicazione dell’utente W02 resta in sospeso. Eseguire W03 e i carichi ordinari indipendenti. Nessuna modifica alle soglie o ai controlli. Restano necessari il recupero del blocco A/A W02 e la sua baseline prima di chiudere la fase. W14 rinviato, W16 a conferma separata.

### D-021 — Formato e fedeltà

[MISURA-SPLASH] `R-20261228-00-prefissi` • Uno schema valido può contenere testo diverso dalla fonte. Nelle prove di copia confrontare byte UTF-8 senza strip o normalizzazione. Annotare separatamente equivalenza NFC e riuso effettivo. Non cambiare i default sulla base del solo W07.

### D-022 — Attribuzione delle attese SSD

29 dicembre 2026. [CODICE] `R-20261229-14-attese` • Il lavoro host comprende operazioni diverse dall’I/O e può sovrapporsi al calcolo residente. Per G0 occorre il tempo sul percorso critico. Non usare come sostituti work_ms, byte, residenza o intervalli classificati ssd_read. D-019 e D-020 invariate. Nessuna autorizzazione alla profilazione o al codice.

### D-023 — Denominatori del decode e profili nativi

29 dicembre 2026. [CODICE] `R-20261229-10-cicli` e `R-20261229-04-qsa` • Su richieste isolate B1 contare tutti i batch per il costo del decode, riservare speculation.cycles alle proposte. In streaming non interpretare il residuo assente come errore nullo. Per la selezione QSA classificare le pipeline block_indexer effettive. Nessun cambio a soglie, fasi o autorizzazioni.

### D-024 — Acquisizione sincronizzata E-14-5

29 dicembre 2026. Autorizzazione utente per il solo collaudo sintetico corretto. Dopo E-14-4 (`R-20261229-14-descrittori`), riaprire la verifica con riferimento scritto direttamente e conferma della seconda mappa prima della chiusura dei file. Il salvataggio del profiler non governa la durata dei descrittori. Resta esclusa la precedente sequenza a ritardo fisso. Nessuna autorizzazione al modello.

### D-025 — Limiti della traccia esterna

29 dicembre 2026. [MISURA-SPLASH] `R-20261229-14-pause` • Nessuna attribuzione di attesa esclusiva dalla sola intersezione GPU e pread. Non ripetere la stessa acquisizione senza nuove informazioni sulle dipendenze. Il rumore CPU è un criterio di validità temporale separato dalla sicurezza. Nessun cambio retroattivo alle soglie o alle campagne.

### D-026 — Confronto diretto prima di altra profilazione

29 dicembre 2026. Direttiva di lavoro. Per ogni idea AIS identificare il meccanismo e il corrispondente nativo. Preferire un confronto controllato con una sola variabile. Misurare il beneficio per l’utente e verificare correttezza, qualità, compatibilità, memoria e stabilità. Usare CPU e GPU per controllare le condizioni o spiegare risultati specifici. Restano valide le soglie di rumore e sicurezza.

Prima proposta E-14-8 (`R-20261229-14-progetto`). Il confronto misura la politica di cache di Splash. L’incidenza totale dell’SSD resta ignota. Nessuna autorizzazione a carichi, modifiche o promozioni. Restano in vigore D-016 e D-020.

### D-027 — Archivio sperimentale esterno

29 dicembre 2026, approvata dall’utente. Conservare rapporti, indice, modello, checksum, diario esteso e comandi storici fuori dal repository. In Git mantenere sintesi, ID delle prove, limiti, decisioni, esiti negativi e istruzioni di ripresa. Seguire la [guida all’archivio](README.md).

## Modello

```text
### D-NNN — Titolo

Data, origine, stato. Contesto in due frasi. Decisione.

*Alternative scartate*: quali e perché.
*Conseguenze*: che cosa cambia, quali documenti aggiornare.
*Prove*: rapporti o riferimenti al codice.
```
