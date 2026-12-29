# 13 — Controllo del ragionamento

| Voce | Valore |
| --- | --- |
| Stato | 🔵 In analisi |
| Priorità · Fase | P1 · 3 |
| Livello di correttezza | L2: accorciare il ragionamento cambia la risposta |
| Dipende da | Fase 0; 10 |
| Riferimenti verificati | Splash `9b9c018a`, AIS `2bdad83cf` |

Aggiunta il 28 dicembre 2026 su osservazione dell'utente: la roadmap iniziale non la conteneva. Priorità e fase confermate dall’utente (D-017). Etichette, soglie e gradini: [manuale](../AIS_SPLASH_OPERATIVITA.md).

## Obiettivo

Ridurre il tempo per arrivare a una risposta **corretta** quando il modello ragiona, e impedire che il ragionamento consumi tutto lo spazio senza rispondere.

## Perché conta

- Qwen4 in Splash ragiona **per impostazione predefinita**, con livello `high` [CODICE, template del modello; UPSTREAM].
- Su Qwen4-35B-A3B UD-Q4_K_M, 49 prove su 108 con prompt difficili hanno esaurito 16K token con il ragionamento ancora aperto, su un M5 Max [UPSTREAM].
- In AIS, su chat brevi con un ibrido da 9B, il ragionamento valeva il 93–97% dei token generati [STORICO-AIS].

[IPOTESI] Nell'uso con ragionamento attivo questa leva pesa più di quasi tutte le altre: meno token generati, non token più veloci.

## In AIS [STORICO-AIS]

Una famiglia intera (`AIS:ais/src/ais_cotcut.hpp`, `AIS:ais/docs/omni-compat/cot-cut.md`):

| Meccanismo | Idea | Esito |
| --- | --- | --- |
| Taglio «heavy hitter» | Chiude quando il ragionamento smette di guardare il prompt | Con la sorpresa e il tetto: vedi sotto |
| Taglio per sorpresa | Chiude dopo una serie di token prevedibili | Come sopra |
| Tetto | 60% del limite di uscita, garantisce spazio alla risposta | Come sopra |
| Instradamento | Risposta rapida senza ragionare; si ragiona solo se la confidenza è bassa | 1,7B: 103 contro 104 su 200, −17% token, −14% tempo; facoltativo; non calcolato sugli ibridi |
| Hotset sul ragionamento | Maschera le parti vecchie | Decode +2,5…+5%; non sugli ibridi |
| Eviction del ragionamento | Toglie i token freddi dalla KV | **Rottura**: il ragionamento non termina |

Il taglio completo (heavy hitter, sorpresa, tetto) su 120 compiti:

| Modello | Corrette, tagliato contro intero | Tempo |
| --- | --- | --- |
| 9B ibrido | 104 contro 111; calcoli 29/40 contro 40/40, codice 40/40 contro 34/40 | 2,7 volte più veloce |
| 1,7B denso | 19 contro 31 (p = 0,012) | 1,8 volte più veloce |

Per questa perdita, dal 28 ottobre 2026 AIS lo tiene **facoltativo** sui Qwen che ragionano. Sul codice il vantaggio nasceva dall'evitare ragionamenti senza fine, che lasciavano la richiesta senza risposta: un effetto che dà anche un semplice tetto.

**Su Qwen4-35B-A3B** (UD-Q3_K_XL, `AIS:ais/q435/recupero/frammenti/`), campioni minuscoli:

| Prova | Esito |
| --- | --- |
| Tre casi, una replica | Intero 3/3 in 19,3 s; heavy hitter 2/3 in 10,2 s; sorpresa 2/3 in 13,0 s; entrambi 3/3 in 18,2 s |
| Quattro casi nuovi | Nessun criterio è scattato: nessun vantaggio |
| Progetto a 21 richieste | Senza ragionamento 6/21 in 6,8 s; con ragionamento 21/21 in 22,7 s |
| Senza ragionamento, poi **un nuovo tentativo ragionato se una verifica esterna fallisce** | 9/9 come sempre ragionato; 18,7 → 15,8 s, −15% |

**Sul fratello da 180B** (Qwen3.8-Flash-Next UD-Q3_K_XL), le stesse 50 domande a scelta multipla MMLU-Pro. Aggiunta il 28 dicembre 2026: mancava dalla prima stesura.

| Modo | Corrette | Tempo del taglio rispetto a questo modo |
| --- | ---: | ---: |
| Taglio per sorpresa | 42/50 | — |
| Ragionamento spento | 41/50 | −49% |
| Ragionamento intero, `xhigh`, tetto 8.192 | 40/50 | −63% |

Taglio contro intero: IC −5,3…+13,8 punti. Tre letture:

1. Qui il taglio non ha perso nulla: l'esito AIS complessivo è **misto**, non negativo.
2. Non ha perso nulla nemmeno il ragionamento spento: domande simili non dicono quanto serva ragionare. W16 deve contenere compiti in cui spento e acceso danno esiti diversi.
3. **Spento non significa più rapido**: il taglio ha richiesto metà del tempo. [IPOTESI] Senza ragionamento il modello svolge i passaggi nella risposta visibile.

AIS non ha comunque attivato il taglio automatico su quel modello: «efficacia non dimostrata».

Conclusione AIS su Qwen4: nessun taglio promosso; «il segnale misurabile non prova che il ragionamento sia finito».

## In Splash oggi [CODICE]

| Bisogno | Già presente | Dove |
| --- | --- | --- |
| Scegliere quanto ragionare | `off`, `low`, `high`, `xhigh` per richiesta; `--default-reasoning-effort`, `--reasoning-effort` | `docs/server.md` |
| Tetto | `thinking_token_budget` per richiesta, `--thinking-token-budget` | `runtime/model/Thinking.hpp` |
| Chiusura naturale | `--thinking-end-text` | `docs/server.md` |
| Fine prematura dentro il ragionamento | `--strict-thinking` | `docs/server.md` |
| Coordinamento con il draft | I token di chiusura sostituiscono le proposte del ciclo | `runtime/ops/Sampling.hpp:30` (`ThinkingCutoff`) |
| Riuso dopo un taglio | La chiusura si ripresenta nel prompt successivo con gli stessi token | `docs/server.md` |
| Diagnosi | `reasoning_tokens` in `usage`; `strict_thinking.thinking_open_at_length` in `/status` | `docs/api.md` |

Il **tetto** AIS è quindi già coperto, e coordinato con la speculazione; in AIS i passi di cattura per il taglio heavy hitter la sospendevano. Per impostazione predefinita, però, **Splash non applica alcun tetto**.

Mancano: un tetto legato allo spazio disponibile, un criterio adattivo, l'instradamento.

## Varianti, in ordine

| Variante | Idea | Codice | Rischio |
| --- | --- | --- | --- |
| THINK-0 | Misura: correttezza e tempo per livello, e curva correttezza/tetto | Nessuno | Nessuno |
| THINK-A | Configurazione consigliata per classe di compito: livello, tetto, testo di chiusura | Nessuno | Basso |
| THINK-B | Verifica e nuovo tentativo: livello basso, poi alto se un controllo deterministico fallisce | Nel client, non nel motore | Basso; serve un verificatore vero |
| THINK-C | Tetto predefinito che riserva spazio alla risposta quando la richiesta ha un limite di uscita | Poco, in `server/` | Medio: cambia un comportamento predefinito |
| THINK-D | Chiusura adattiva da un segnale | `runtime/model/Thinking.hpp` e campionamento | Alto: in AIS ha perso compiti |

**THINK-0 misura la sensibilità ai tetti.** A temperatura 0 confrontare 256, 512, 1K, 2K, 4K e 8K. Verificare che i prefissi coincidano prima di interpretare i risultati come tagli della stessa traiettoria. La correttezza può variare in modo non monotono.

**Cicli.** Un ragionamento che si ripete consuma tutto il limite. AIS applica una penalità solo quando la coda diventa periodica, tre ripetizioni e almeno 24 token (`AIS:ais/src/ais_loop_guard.hpp`), perché una penalità fissa rovina tool call e codice. Splash ha solo `repetition_penalty`, sempre attiva se impostata. Sul GGUF di Qwen4 upstream ha contato 0 cicli su 108 prove: in W16 si contano, e si interviene solo se compaiono.

THINK-D si apre solo se quella curva mostra una coda inutile ampia. Segnali candidati: sorpresa dei token accettati e, su Qwen4, le maschere QSA della scheda [04](04_relevance_metal.md) al posto degli heavy hitter. Deve battere un tetto fisso scelto sugli stessi compiti, altrimenti resta il tetto.

## Invarianti e DFlash2

- Il criterio si valuta **per token accettato, nell'ordine del cammino**, mai per ciclo: altrimenti il punto di taglio dipenderebbe da quante righe si verificano.
- Mai un taglio dentro una tool call, un carattere incompleto o un output vincolato da grammatica: la regola esiste già per il tetto.
- Una risposta tagliata deve restare riutilizzabile nel turno successivo.
- Il ragionamento è testo poco prevedibile: si misura l'accettazione separatamente per ragionamento e risposta.

## Generalizzazione

Tetto e livello valgono per ogni modello che ragiona. I marcatori vengono dal template, come fa già Splash. Un segnale di THINK-D si valida su almeno due famiglie.

## Misure

- **Workload**: W16, con verifica automatica; W11 per i tempi; W08 per l'effetto sugli agenti.
- **Metriche primarie**: tempo per risposta corretta; compiti corretti; quota di risposte mai arrivate.
- **Sempre insieme**: token di ragionamento e token visibili, cicli ripetitivi, correttezza **per classe**. Una media nasconde la perdita, che in AIS era tutta nei calcoli.

## Accettazione e abbandono

- **THINK-A, THINK-B**: tempo di sessione −10% o più; il compromesso su ogni classe è dichiarato e lo sceglie l'utente.
- **THINK-C, THINK-D**, che agirebbero da soli: almeno 200 compiti appaiati, perdita netta entro 1 punto, nessuna classe oltre 3 punti.
- **Abbandono di THINK-D**: la curva di THINK-0 non mostra una coda inutile, oppure il tetto fisso va altrettanto bene.

## Rischi

| Rischio | Contromisura |
| --- | --- |
| Risposte sbagliate ma più veloci | Correttezza per classe, mai solo il tempo |
| Campioni piccoli, come nelle prove Qwen4 di AIS | Numero di compiti fissato prima |
| Prove lunghe e calde | Un livello per campagna, sotto guardiano |

**Rollback**: opzioni per THINK-A; revert per le altre.

## Preparazione del pilota W16 [CODICE]

Verifica documentale del 28 dicembre 2026. In `$ART`, `strumenti/one.py` invia i quattro quesiti di `workload/W16.json` e salva risposte e stato. Controlla il successo della richiesta, senza confrontare la risposta con la soluzione. Le 22 configurazioni in [PROSSIMA_SESSIONE](../PROSSIMA_SESSIONE.md) danno 88 richieste su quattro compiti distinti. Servono per collaudare la raccolta.

- Nelle etichette del runner `-0` omette il campo `thinking_token_budget`. Verificare che il server non erediti un tetto. Inviare esplicitamente zero all’API spegnerebbe il ragionamento ([server](../../server.md#thinking-token-budget)). Il limite complessivo rimane 9.216 token.
- Prima della raccolta preparare un verificatore offline. Abbinare per indice, confrontare l’intera risposta visibile con la soluzione dopo la sola rimozione degli spazi bianchi esterni, senza estrarre sottostringhe. Registrare separatamente errori di trasporto, risposte assenti, troncamenti, esattezza, durata e token per classe. Verificare su esempi positivi e negativi. Segnare come non misurati cicli o accettazione per fase se mancano i dati necessari.
- Confrontare prima off e high senza tetto specifico. Se i casi non distinguono i livelli, ampliare e congelare un insieme separato prima di spendere tempo sull’intera curva. Nessuna conclusione per classe da un solo quesito. I limiti fissi non collaudano THINK-D.

## Esperimenti

| ID | Scopo | Stato | Rapporto |
| --- | --- | --- | --- |
| E-13-0 | THINK-0, livelli e curva dei tetti | Verificatore e campione sintetico preparati. Misura da eseguire | `R-20261229-13-pilota` |
