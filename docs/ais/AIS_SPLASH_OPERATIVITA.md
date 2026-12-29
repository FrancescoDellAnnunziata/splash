# AIS → Splash: manuale operativo

Documento permanente del progetto che valuta, e dove conviene trasferisce, le ottimizzazioni di AIS (fork di llama.cpp) nel motore nativo di Splash. Contiene le regole: chi apre una sessione le legge prima di toccare qualunque cosa. Le regole valgono per ogni agente (Codex, Claude Code o altro) e per chi lavora a mano.

Creato il 28 dicembre 2026 su Splash 1.9.2, commit `9b9c018a`.

## 1. Come si legge questa cartella

| Ordine | Documento | Risponde a |
| ---: | --- | --- |
| 1 | [STATUS.md](STATUS.md) | A che punto siamo, che cosa è bloccato, che cosa è autorizzato |
| 2 | [PROSSIMA_SESSIONE.md](PROSSIMA_SESSIONE.md) | Che cosa fare adesso, con il prompt pronto |
| 3 | questo manuale | Con quali regole |
| 4 | [ROADMAP.md](ROADMAP.md) | In quale ordine, con quali ingressi e uscite di fase |
| 5 | [ARCHITETTURA.md](ARCHITETTURA.md) | Come funzionano i due motori e dove si interviene |
| 6 | [BASELINE.md](BASELINE.md) | Con che cosa si confronta e come si misura |
| 7 | [DECISIONI.md](DECISIONI.md) | Che cosa è stato deciso e perché |
| 8 | [ESPERIMENTI_SCARTATI.md](ESPERIMENTI_SCARTATI.md) | Che cosa non rifare, e a quali condizioni riaprirlo |
| 9 | [COPERTURA_AIS.md](COPERTURA_AIS.md) | Dove è finita ogni funzione di AIS |
| 10 | `optimizations/` | Le quattordici schede tecniche |
| 11 | [README.md](README.md) | Come si archivia un esperimento |

Le quattordici schede:

| # | Scheda | # | Scheda |
| ---: | --- | ---: | --- |
| 01 | [LIVE](optimizations/01_live.md) | 08 | [Compact KV](optimizations/08_compact_kv.md) |
| 02 | [Delta reuse](optimizations/02_delta_reuse.md) | 09 | [Span esatte](optimizations/09_exact_spans.md) |
| 03 | [Checkpoint](optimizations/03_checkpoint.md) | 10 | [DFlash2](optimizations/10_dflash2.md) |
| 04 | [Relevance Metal](optimizations/04_relevance_metal.md) | 11 | [Coding agent](optimizations/11_coding_agent.md) |
| 05 | [Micro-prefill](optimizations/05_micro_prefill.md) | 12 | [Politiche adattive](optimizations/12_adaptive_policy.md) |
| 06 | [Buffer scout](optimizations/06_scout_buffers.md) | 13 | [Ragionamento](optimizations/13_thinking.md) |
| 07 | [Hotset](optimizations/07_hotset.md) | 14 | [Esperti in streaming](optimizations/14_expert_streaming.md) |

**Fonte unica.** Ogni fatto vive in un solo documento e gli altri vi rimandano: le soglie qui (§10), lo stato delle schede in STATUS, i numeri in BASELINE e nei rapporti, i motivi in DECISIONI. Se due documenti si contraddicono vale la fonte unica, e la contraddizione si corregge nella stessa sessione.

## 2. Percorsi e nomi

Gli altri documenti usano solo questi nomi simbolici.

| Nome | Percorso | Regola |
| --- | --- | --- |
| `$SPLASH` | `$HOME/Desktop/splash` | Checkout principale, branch `mie-modifiche`. Qui si scrive solo `docs/ais/`, salvo autorizzazione |
| `$AIS` | `$HOME/Desktop/llama.cpp` | Sorgente AIS. **Sola lettura, sempre.** Contiene modifiche locali non committate |
| `$BASE` | `$HOME/Desktop/splash-ais-base` | Worktree della baseline, fermo sul commit di riferimento. Creato in Fase 0 |
| `$EXP` | `$HOME/Desktop/splash-ais-NN-slug` | Un worktree per esperimento, su un branch `ais/NN-slug` |
| `$ART` | `$HOME/Desktop/AIS-Splash-artefatti` | Risultati grezzi, log, binari conservati. Fuori da ogni repository. Creato in Fase 0 |

`$HOME/Desktop/llama.cpp_vanilla` non si modifica e non vi si cancella nulla.

I sorgenti AIS si citano con il prefisso `AIS:` e il percorso dalla radice di `$AIS`, per esempio `AIS:ais/src/ais_encode.hpp:112`. Il prefisso serve anche a `dev/tools/check_architecture.py`, che respinge nei Markdown i percorsi di file inesistenti in Splash (§5).

Identificativi:

- decisione `D-NNN`; scheda `NN`, da 01 a 14;
- esperimento `E-NN-k`, dove `k` è progressivo nella scheda (`E-00-k` per la Fase 0);
- rapporto `R-AAAAMMGG-NN-slug`; workload da `W01` a `W16` ([BASELINE.md](BASELINE.md)).

## 3. Etichette di evidenza

Ogni affermazione quantitativa, e ogni affermazione da cui dipende una scelta, porta una di queste etichette.

| Etichetta | Significato | Può sostenere una promozione? |
| --- | --- | --- |
| **[STORICO-AIS]** | Misurato in AIS, su un altro motore e con altri pesi | No |
| **[UPSTREAM]** | Dichiarato nella documentazione di Splash, su altro hardware | No |
| **[CODICE]** | Verificato leggendo i sorgenti al commit indicato | No: dice che cosa fa il codice, non quanto costa |
| **[CALCOLO]** | Aritmetica da costanti del codice, con la formula visibile | No |
| **[IPOTESI]** | Attesa non verificata | No |
| **[MISURA-SPLASH]** | Misurato su questo Mac con Splash; richiede l'ID di un rapporto | Sì |

Regole:

1. Un numero senza etichetta è un errore da correggere.
2. **[MISURA-SPLASH]** senza ID di rapporto non è ammesso.
3. Un risultato AIS non diventa mai una previsione per Splash: si scrive che cosa ha dato in AIS e, separatamente, che cosa si ipotizza qui.
4. Un campo non misurato si scrive «non misurato», mai con una stima.
5. Percentuali di campagne diverse non si sommano.

## 4. Stati

| Stato | Significato | Si esce con |
| --- | --- | --- |
| ⬜ Da studiare | Nessuna analisi | Scheda compilata |
| 🔵 In analisi | Analisi statica fatta, nessun esperimento valido | Rapporto di misura del margine |
| 🟡 Sperimentale | Codice in un branch isolato | Rapporto di accettazione |
| 🟢 Validato | Soglie e correttezza superate, non ancora integrato | Decisione dell'utente |
| 🟣 Promosso | Integrato nel branch dell'utente | Rollback, se una regressione lo richiede |
| 🔴 Scartato | Chiuso con prova negativa | Condizione di riapertura soddisfatta |
| ⚫ Sospeso | Fermo per una dipendenza o una scelta | Dipendenza risolta |

Una scheda può contenere varianti in stati diversi; lo stato della scheda è quello della variante più avanzata ancora aperta. Un'ottimizzazione che risulta già coperta da Splash si chiude come 🔴 con motivo «già coperta»: è un esito utile, non un fallimento.

## 5. Regole di Splash che vincolano il progetto

Fonti: `CONTRIBUTING.md`, `docs/validate.md`, `dev/tools/check_architecture.py`.

- **Una regola per tutti i casi**, senza casi speciali, flag o espedienti; una modifica elimina il meccanismo che sostituisce. Il requisito «reversibile» di questo progetto si ottiene quindi con build A/B e branch, non lasciando interruttori nel codice promosso. Un'opzione sperimentale è ammessa in un branch `ais/…` e sparisce prima della promozione (D-007).
- **Prima una regola fissa con riscontro misurato**; uno stimatore solo dopo che un A/B lo mostra migliore di una baseline semplice.
- **Strati**: `runtime/engine` non dipende da operatori e Metal fuori dalle eccezioni elencate; `runtime/model` non lancia pipeline Metal direttamente; nessun nome di client nel motore di produzione.
- **Bilancio di righe**: `runtime/engine` contiene 29.619 righe di produzione su un massimo di 31.312, quindi ne restano 1.693 [CODICE, 28 dicembre 2026]. Un intervento che le consuma si progetta in riduzione.
- **Rapporti fuori dai sorgenti**: upstream chiede di tenere rapporti generati, profili, percorsi locali e note sperimentali fuori dai commit. `docs/ais/` esiste per scelta dell'utente e vive solo nel fork: **non va mai proposta upstream** e nessun commento nel codice può citarla.
- **Il fork `origin` è pubblico.** Prima di un eventuale push l'utente decide se questa cartella deve uscirne, perché contiene percorsi locali. Mai scrivervi email, chiavi, token, prompt personali o contenuti di conversazioni reali.
- `docs/` non entra nell'identità di build, calcolata su `runtime/` e `dev/tools/build_identity.py` [CODICE]: aggiornare questi documenti non invalida un binario. `make release-check` pretende però un albero pulito.

## 6. Autorizzazioni

L'autorizzazione vale per la sessione e per l'azione nominata. In caso di dubbio non si procede.

| Azione | Serve un'autorizzazione esplicita? |
| --- | --- |
| Leggere i due repository, stato git, stato dell'host | No |
| Scrivere in `docs/ais/` | No, finché l'utente non la revoca |
| Creare worktree, branch, `$ART` | Sì |
| Compilare, eseguire test | Sì |
| Avviare il modello, inferenze, benchmark | Sì, per campagna (§8) |
| Modificare sorgenti in un worktree `ais/…` | Sì, per scheda e variante |
| Modificare sorgenti in `$SPLASH` (promozione) | Sì, per singola modifica |
| Commit | Sì |
| Push, pull request, qualunque pubblicazione | Sì, ogni volta |
| Modificare pesi, installazioni, `$AIS`, `iogpu.wired_limit_mb`, opzioni di sistema | Sì, e di norma non serve mai |
| Cancellare file che la sessione non ha creato | Sì, nominando i file |

Un'azione bloccata da permessi o regole non si aggira con un altro strumento: si finisce il resto e si riferisce il blocco.

## 7. Sviluppo incrementale

Ogni ottimizzazione percorre gli stessi gradini. Non si sale al successivo senza l'uscita del precedente.

| Gradino | Contenuto | Uscita | Se fallisce |
| --- | --- | --- | --- |
| G0 Margine | Misura, senza codice nuovo, del costo che l'ottimizzazione può eliminare | Il margine massimo supera la soglia di §10 | 🔴 «già coperta» o «margine insufficiente» |
| G1 Progetto | Variante minima, invarianti, test previsti, criterio di abbandono scritto prima | Scheda aggiornata, D-NNN | Resta 🔵 |
| G2 Prototipo | Un solo meccanismo, in `$EXP`, con i test che falliscono prima e passano dopo | Test verdi, zero differenze a funzione spenta | Correzione o 🔴 |
| G3 Correttezza | Protocollo di §11 al livello dichiarato | Nessuna violazione | 🔴 o ritorno a G1 |
| G4 Prestazioni | ABBA esplorativo, poi di accettazione (§9) | Soglie di §10 | 🔴 con rapporto |
| G5 Generalità | Almeno un'altra famiglia, o prova che il percorso non la tocca | Nessuna regressione | Perimetro ristretto per capacità, mai per nome |
| G6 Promozione | §13 | 🟣 | Rollback |

Regole di condotta:

- **Una variabile per volta.** Due meccanismi in un branch rendono illeggibili entrambi.
- **Il margine prima del codice.** Il guadagno massimo di un'ottimizzazione è il costo che elimina; se G0 lo mostra sotto soglia, la scheda si chiude senza scrivere codice.
- **Il criterio di abbandono si scrive prima della misura** e non si sposta dopo.
- **Diff minimo**: riusare i meccanismi di Splash; se la modifica ne sostituisce uno, rimuovere il vecchio.
- **Il profilo non è la misura**: attribuzione per kernel, contatori aggiuntivi e log si usano in esecuzioni separate da quelle cronometrate.

## 8. Sicurezza hardware

La macchina è un portatile con M4 e 32 GiB. Nessuna misura vale un arresto forzato. Le regole derivano dal guardiano AIS (`AIS:ais/q435/guard.py`, `AIS:ais/q435/thermal.py`), adattate a Splash.

### 8.1 Prima di ogni campagna

Una campagna è un gruppo di carichi autorizzati insieme. L'utente conferma che il Mac è su una superficie adatta, raffreddato e non in uso. Poi si verifica:

| Controllo | Valore richiesto | Come |
| --- | --- | --- |
| Alimentazione | AC | `pmset -g batt` |
| Stato termico | `nominal` da almeno 120 s | `NSProcessInfo.thermalState`; `pmset -g therm` senza avvisi |
| Pressione di memoria | 1 | `sysctl -n kern.memorystatus_vm_pressure_level` |
| Swap | Valore iniziale annotato, idealmente 0 | `sysctl vm.swapusage`, `vm_stat` |
| Disco libero | ≥ 20 GiB | `df -h /` |
| Altri motori | Nessuno | `pgrep -fl "splash|llama-server|ais_prob"` |
| Porta | Libera | Il runner la rifiuta se risponde |

### 8.2 Durante il carico

Un guardiano esterno campiona ogni 0,5 s e **interrompe subito** se si verifica una di queste condizioni:

- stato termico `serious` o `critical`, o un avviso di `pmset -g therm`;
- pressione di memoria diversa da 1;
- swapout oltre il valore iniziale;
- alimentazione non più AC;
- disco libero sotto 12 GiB;
- durata oltre il limite dichiarato per il carico;
- secondo motore attivo.

L'arresto invia SIGINT al server, che è il suo arresto pulito; dopo 60 s SIGTERM, dopo altri 30 s SIGKILL al solo gruppo di processi avviato dalla campagna. Non si termina mai un processo che la sessione non ha avviato.

L'harness di Splash (`dev/benchmarks/serving/run.py`) registra stato termico, pressione e processi, ma **non interrompe** su swapout, disco o alimentazione [CODICE]: da solo non basta.

### 8.3 Dopo un arresto

1. Il giro è nullo e si conserva come tale (§14).
2. Si attende `nominal` per almeno 10 minuti e il ritorno di pressione e swap ai valori iniziali.
3. Non si ripete lo stesso carico: prima si riduce (contesto, `--max-memory`, durata) o si chiede all'utente.
4. Due arresti nella stessa campagna la chiudono.

### 8.4 Un carico pesante alla volta

Un solo modello caricato, un solo server, nessuna compilazione durante una misura. Un lock in `$ART` impedisce a due sessioni di partire insieme.

## 9. Memoria, temperatura, benchmark riproducibili

### 9.1 Memoria

- Il primo avvio di una configurazione usa un tetto prudente, `--max-memory 20G`; si sale per gradi verso l'automatico solo se il giro precedente è finito senza eventi.
- Nei confronti A/B `--max-memory`, `--expert-memory` e `--ple-memory` sono **fissi e uguali**: lo store automatico degli esperti cresce e cede memoria secondo l'host, quindi due giri identici possono tenere in RAM quote diverse di esperti [CODICE, UPSTREAM].
- `--expert-memory` con un valore fisso **non restituisce memoria sotto pressione** [UPSTREAM]: rende i giri confrontabili ma toglie una protezione. Si usa solo sotto guardiano, con un valore già provato in Fase 0.
- Si registrano `memory_plan`, `memory_governor`, `streamed_experts` e `memory_governor.host_telemetry.phys_footprint_bytes` da `/status`. RSS, footprint, memoria Metal e page cache sono grandezze diverse e non si confrontano fra loro.
- Le lunghezze salgono 512 → 2K → 4K → 8K → 16K → 32K → 64K → 128K. Si passa alla successiva solo se la precedente è finita entro il tempo previsto e senza eventi.

### 9.2 Temperatura

- Ogni giro parte da `nominal`. Un campione cronometrato con stato `fair` si marca «disturbato» ed esclude il giro dai confronti: su alcuni Mac i clock calano già a `fair` [UPSTREAM]. `check.py` scarta da solo soltanto `serious` e `critical` [CODICE]: `fair` va controllato a parte.
- Fra due giri si attende il ritorno a `nominal` e almeno 120 s; le attese sono uguali per A e B.

### 9.3 Protocollo A/B

1. **Stesso tutto, tranne la variabile**: commit di base, pesi, draft, opzioni, prompt, seed, client, ordine, stato della cache.
2. **Ordine ABBA**: R1 A, R2 B, R3 B, R4 A, con almeno 3 campioni validi per giro, scartando il riscaldamento dichiarato.
3. **A/A prima di A/B**: in Fase 0 lo stesso binario si confronta con sé stesso. Il rumore che ne risulta è il minimo sotto cui nessun effetto è credibile.
4. **Verdetto** con `dev/benchmarks/abba.py`: rumore = massimo fra |R1−R4| e |R2−R3|, relativo alla media della coppia; oltre il 5% il confronto è **inconcludente**; una regressione passa solo entro max(2%, 2 × rumore).
5. **Un beneficio** è credibile se supera la soglia di §10 **e** 2 × rumore.
6. **Esplorativo**: un blocco ABBA. **Accettazione**: tre blocchi ABBA, distribuiti su almeno due avvii a freddo distinti.
7. Si riportano mediana, minimo, massimo e tutti i campioni. Nessun campione si toglie dopo aver visto il risultato, se non per una regola scritta prima.

### 9.4 Profili di esecuzione

| Profilo | Scopo | Opzioni |
| --- | --- | --- |
| `P-DEF` | Quello che vive l'utente | Predefinite, con memoria fissata |
| `P-RIP` | Output ripetibili e confronti numerici | `--verify-rows all --max-concurrent-requests 1`, contesto e memoria fissati |

Con esperti in streaming `--verify-rows auto` cambia le righe verificate da un'esecuzione all'altra, quindi anche i vicini d'arrotondamento: per confrontare i token serve `P-RIP`. Per un confronto a freddo ogni richiesta usa un `cache_salt` nuovo; per uno a caldo la sequenza di richieste è identica. I dettagli sono in [BASELINE.md](BASELINE.md).

### 9.5 Che cosa si registra sempre

Commit, `git status --porcelain`, build id e SHA-256 del binario e del metallib, revisioni e SHA dei pesi, opzioni complete, versione di macOS, profilo, workload, ordine dei giri, stato termico, pressione, swapout e disco prima e dopo, ogni campione grezzo, `/status` prima e dopo. Il modello è in `$ART/documentazione/reports/MODELLO_RAPPORTO.md`.

## 10. Soglie

Unica fonte delle soglie. Derivano dal protocollo AIS (`AIS:ais/q435/DA-PROVARE.md`) e dalla roadmap approvata.

| Grandezza | Soglia |
| --- | ---: |
| Decode, miglioramento | ≥ 5% |
| Prefill o TTFT, miglioramento | ≥ 10% |
| Speculazione, miglioramento netto end-to-end | ≥ 10% |
| Tempo di sessione multi-turno, riduzione | ≥ 10% |
| Memoria, riduzione per interventi dedicati | ≥ 1 GiB |
| Memoria, interventi locali su un buffer | ≥ 10% del buffer interessato, senza altre regressioni |
| Regressione massima di ogni altra metrica primaria | ≤ 3%, e comunque entro il limite di `dev/benchmarks/abba.py` |
| Aumento di footprint | ≤ 3% |
| Contaminazioni fra sessioni | 0 |
| Errori di stato, crash, errori Metal | 0 |
| Errori di copia esatta introdotti | 0 |

Basta una soglia di beneficio, sulla metrica dichiarata prima. Tutte le soglie di danno valgono sempre. Un errore funzionale prevale su qualunque guadagno.

## 11. Correttezza numerica e funzionale

### 11.1 Livelli

Ogni variante dichiara in G1 il proprio livello.

| Livello | Quando | Criterio |
| --- | --- | --- |
| L0 Identità | La modifica non deve cambiare i numeri: trasporto, memoria, contatori | In `P-RIP`: stessi token e stessi logits |
| L1 Equivalenza | Cambia il punto di ripresa o la divisione in blocchi, non l'informazione | KL entro i limiti dell'oracolo di Splash |
| L2 Approssimazione | Il modello vede meno, o vede valori diversi | L1 non applicabile: qualità non inferiore su suite dichiarate, oltre a L0 a funzione spenta |

Limiti L1 dell'oracolo `reply_state_cold` [UPSTREAM]: 5,7e-2 per l'architettura Qwen4, 1,3e-2 per gli altri modelli GDN, 1,2e-3 per ogni altro stato. **Un prefill a freddo e una ripresa dallo stato della risposta non sono bit-identici in Splash**, nemmeno senza modifiche: pretenderlo farebbe scartare interventi corretti (D-005).

### 11.2 Verifiche obbligatorie

- **Stato e cache**: due sequenze che condividono pagine, rimozione di un tratto interno da una sola, blocchi QSA che terminano a metà pagina; poi append, copia, ripristino, sfratto e riuso dello slot. È la traduzione del test KV che AIS impone (`AIS:ais/q435/DA-PROVARE.md`).
- **Isolamento**: due conversazioni con prefissi uguali e `cache_salt` diversi non condividono nulla; nessun token dell'una compare nell'altra.
- **Interruzioni**: cancellazione durante prefill, decode e cattura; sospensione e ripresa; stop sequence; limite di token; client che si disconnette.
- **Copia esatta**: riscrittura di un file, edit di un file letto molti turni prima, JSON e argomenti delle tool call.
- **Fine del flusso**: `finish_reason`, `usage`, evento finale, codice d'uscita del server.

Gli strumenti sono `make check`, i test in `dev/tests/engine/`, l'oracolo `make test-real`, `dev/benchmarks/teacher_logits.mm` con `dev/benchmarks/logit_compare.py`, e `make test-http-real`. `make test-agent-real` avvia i client di programmazione installati sul Mac ed esegue comandi generati nel proprio spazio di prova: richiede sempre un'autorizzazione separata. Su macOS 27.3 la validazione degli shader non compila alcuni kernel: `docs/validate.md` indica `METAL_TEST_ENV=`.

## 12. Compatibilità con DFlash2

Il draft non è un accessorio: ogni ottimizzazione che tocca stato, KV, prefill o decode deve lasciarlo coerente. Invarianti [CODICE], spiegate in [ARCHITETTURA.md](ARCHITETTURA.md):

1. Ogni stato composito pubblicato ha una finestra draft completa: `min(token, 2048)` righe che terminano al confine dello stato.
2. Le lunghezze di target e draft avanzano insieme; un confine è multiplo di 32 token.
3. Nessuno scrive o cede gli anelli del draft mentre la coda speculativa del ciclo precedente può ancora leggerli (`dropDraftAhead`, `settleTail`).
4. La cattura in decode sigilla lo stato solo se la lane ha trattenuto tutte le righe prima del confine.
5. Il draft legge gli hidden catturati dal target: se una riga non attraversa gli strati catturati, non può entrare nella finestra. Una variante che salta strati lascia quindi esatte almeno le ultime 2.048 posizioni.
6. Il prefill resta pieno se il piano del contesto draft richiede quelle righe (`planDraftContext`).

Prova obbligatoria per ogni scheda: con e senza la modifica, stessa sequenza di workload W02, W07, W09 e W10, confrontando token proposti e accettati, righe verificate e tempo per ciclo. Un miglioramento di prefill che riduce l'accettazione si giudica sul tempo totale. Non si introduce un secondo motore speculativo (D-010).

## 13. Isolamento, promozione, rollback

### 13.1 Isolamento

- Un worktree e un branch per esperimento, creati dal commit della baseline. `$BASE` non si modifica mai.
- Ogni worktree ha il proprio `build/`. **Non si misura mai un binario di `$SPLASH/build/`**: quello presente il 28 dicembre 2026 è contaminato (D-006).
- Prima di ogni misura il build id del binario deve coincidere con quello dei sorgenti del suo albero (`make verify-build-identity`), e l'albero dev'essere pulito.
- I pesi si leggono dall'installazione esistente e non si copiano.
- Il `.venv` è condiviso con `$SPLASH`: nei worktree non si usano target che lo aggiornano ([BASELINE.md](BASELINE.md), E-00-1). Un esperimento che cambia i requisiti Python ha bisogno di un ambiente proprio.
- Una cache persistente di prova usa sempre un `--cache-dir` proprio in `$ART`.

### 13.2 Promozione

Servono tutte:

1. gradini da G0 a G5 superati, con rapporti collegati;
2. diff rivisto riga per riga, senza opzioni sperimentali residue;
3. `make check` verde e `runtime/engine` entro il bilancio di righe;
4. tag locale o SHA del punto di ritorno annotato in STATUS;
5. **approvazione esplicita dell'utente sulla singola modifica**.

### 13.3 Rollback

- Prima della promozione si scrive il comando di ritorno, di norma `git revert` del singolo commit: per questo una promozione è un commit unico.
- Il binario precedente resta in `$ART` con SHA-256 e build id fino alla promozione successiva.
- Si torna indietro **subito** per contaminazione, errore di stato, crash o copia errata; dopo una conferma ABBA per una regressione oltre soglia.
- Se il formato degli stati o della cache su SSD cambia, il rollback comprende una cache nuova: mai leggere con un binario uno stato scritto da un altro formato.
- Il rollback si registra in STATUS, DECISIONI e nella scheda.

## 14. Risultati negativi

- Un esperimento fallito riceve lo stesso rapporto di uno riuscito, e una riga in [ESPERIMENTI_SCARTATI.md](ESPERIMENTI_SCARTATI.md) con prova, causa e **condizione di riapertura**.
- «Inconcludente» non è «negativo»: resta aperto, con il motivo.
- Un giro interrotto dal guardiano si archivia con la condizione che l'ha fermato.
- Prima di iniziare una variante si cerca in quel registro. Riaprire una linea chiusa richiede che la condizione sia soddisfatta e una nuova decisione D-NNN.
- Nessun rapporto si modifica dopo la chiusura: le correzioni si aggiungono in coda, datate.

## 15. Continuità fra sessioni

Una sessione non eredita nulla dalla memoria di quella precedente: eredita questi file.

### 15.1 Apertura

1. Leggere STATUS, PROSSIMA_SESSIONE, questo manuale e la scheda interessata.
2. Verificare, senza fidarsi del testo: `git -C $SPLASH rev-parse HEAD`, `git status --porcelain`, `git worktree list`, HEAD di `$AIS`, processi motore attivi.
3. Se la realtà differisce da STATUS, fermarsi, correggere STATUS e capire perché prima di lavorare.
4. Dichiarare all'utente obiettivo, perimetro e autorizzazioni che servono.

### 15.2 Durante

- Un solo obiettivo per sessione. Una scoperta fuori perimetro si annota in STATUS e non si insegue.
- I risultati si scrivono nel rapporto **mentre** arrivano: una sessione può finire senza preavviso.
- Una sola sessione alla volta scrive in un worktree.

### 15.3 Chiusura

1. Nessun processo della sessione ancora attivo.
2. Rapporto completo, o marcato «interrotto» con il punto esatto.
3. Aggiornare STATUS (stato e ultima sessione), la scheda, DECISIONI se si è deciso, ESPERIMENTI_SCARTATI se si è chiuso.
4. Riscrivere PROSSIMA_SESSIONE con un prompt eseguibile da chi non ha visto nulla.
5. Eseguire i controlli di §16.

## 16. Manutenzione dei documenti

Prima di chiudere una sessione che li ha toccati, da `$SPLASH`:

```sh
python3 -B dev/tools/check_architecture.py   # riferimenti a file inesistenti
git diff --check                             # spazi finali
git status --porcelain                       # solo ciò che ci si aspetta
```

Inoltre: ogni collegamento interno esiste; gli stati in STATUS coincidono con le schede; ogni **[MISURA-SPLASH]** cita un rapporto esistente; i riferimenti `file:riga` valgono per il commit scritto nella scheda e, dopo un aggiornamento da upstream, si ricontrollano cercando il simbolo indicato accanto.

## 17. Checklist breve

**Prima di misurare**: autorizzazione · AC · `nominal` · pressione 1 · disco ≥ 20 GiB · nessun altro motore · albero pulito · build id verificato · profilo e workload dichiarati · criterio di abbandono scritto · guardiano attivo.

**Prima di dichiarare un risultato**: verdetto non inconcludente · A/A noto · soglia e 2 × rumore superati · nessuna soglia di danno violata · correttezza al livello dichiarato · DFlash2 confrontato · campioni grezzi in `$ART` · rapporto scritto.

**Prima di chiudere**: processi fermi · STATUS · scheda · registro dei negativi · prossima sessione · controlli di §16.
