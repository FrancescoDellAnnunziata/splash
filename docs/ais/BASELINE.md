# Baseline

Con che cosa si confronta ogni esperimento e come lo si misura. Etichette e soglie: [AIS_SPLASH_OPERATIVITA.md](AIS_SPLASH_OPERATIVITA.md) §3 e §10.

> **Stato: diagnostica disponibile, baseline temporale P-DEF non misurata.** [MISURA-SPLASH] `R-20261228-00-build` documenta la parte A. Il §2 contiene solo riferimenti esterni.

## 1. Identità

### 1.1 Macchina

Rilevata in sola lettura il 28 dicembre 2026.

| Voce | Valore |
| --- | --- |
| SoC | Apple M4, CPU 10 core (4P + 6E), GPU 10 core, famiglia Apple9 |
| Memoria | 34.359.738.368 B (32 GiB) |
| Sistema | macOS 27.3.1 (26C91), Metal 4 |
| `iogpu.wired_limit_mb` | 0, cioè il limite predefinito |
| Disco `/` | 228 GiB, 40 GiB liberi |
| A riposo | Alimentazione AC, nessun avviso termico, pressione 1, swap 0 |

Il disco libero conta: servire l'intera finestra da un milione di token richiede circa 22 GiB liberi per lo spill [UPSTREAM].

### 1.2 Software

| Voce | Valore |
| --- | --- |
| Splash | 1.9.2, commit `9b9c018a3c98277a1c245917b24a96858ec18f5a`, 25 dicembre 2026 |
| Branch | `mie-modifiche`, albero pulito prima di questa documentazione |
| Python del checkout | 3.13.5 in `.venv` |
| AIS, solo riferimento | commit `2bdad83cf`, branch `ais-port-20261009`, con modifiche locali non committate |

### 1.3 Pesi

Gli SHA-256 sono i nomi dei blob nella cache Hugging Face; non sono stati ricalcolati.

| Componente | Revisione o file | Byte | SHA-256 |
| --- | --- | ---: | --- |
| Target | `unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M`, rev. `3260a77d6f04ad2a5b227b1915b6a1d148140fad` | | |
| Parte 1 | esperti e strati | 23.664.328.800 | `d37d19099ff3c2eebc58c0bea9e0919fb4a1a4697d61e6081660762489b5f433` |
| Parte 2 | tabella PLE | 11.520.258.240 | `419b93856e79a6f2338160d98d3b6b75042c57786af92c3010405b7b808dc4b4` |
| Visione | mmproj BF16 | 902.822.144 | `db3ccef7…` (abbreviato) |
| Draft | `incoai/Qwen4-35B-A3B-DFlash2`, rev. `c57d1bbcaafd9d1f76926faeec721d46328d4272` | 790.326.328 | `9b707b7f542bedc150929ccaa303f1d9a86214d9ea8dabdb24f09189373881a1` |

AIS usava UD-Q3_K_XL, oggi assente: un confronto diretto AIS–Splash non è possibile e non è un obiettivo. **I confronti sono solo Splash contro Splash.**

### 1.4 Il binario presente non è utilizzabile

`$SPLASH/build/splash` (6.691.864 B, 28 dicembre 2026 10:57, build id `src-acb6f28908d63fb167129c50956007a702d8d694e11e09179b75d56e8ca2f443`) contiene la stringa `SPLASH_LIVE_PREFILL`, assente dai sorgenti: proviene da una prova poi annullata. Vale lo stesso per `$SPLASH/build/engine-tests/engine`. Decisione D-006: la baseline si costruisce da zero in `$BASE`. Nulla è stato cancellato.

## 2. Riferimenti esterni, da non usare come baseline

### 2.1 Splash su altro hardware [UPSTREAM]

| Mac | File | Decode | Altro |
| --- | --- | ---: | --- |
| M4, 16 GB, 10 core GPU | UD-Q2_K_XL | 31–42 token/s | 29–39% degli esperti in RAM; 3.422 token, primo token dopo 6,8 s |
| M6, 24 GB, 12 core GPU | UD-Q4_K_M | 57–72 token/s | Metà degli esperti in RAM; 8K, primo token dopo 3,1–3,8 s |
| M5 Pro, 64 GB, 20 core GPU | UD-Q4_K_M | 222 token/s | Tutti gli esperti in RAM |

Nessuna riga corrisponde a questa macchina: la prima ha metà della memoria e altri pesi, le altre un'altra GPU. Servono solo a riconoscere un risultato implausibile.

### 2.2 Storico AIS su Qwen4-35B-A3B [STORICO-AIS]

Stesso Mac, pesi UD-Q3_K_XL, KV F16, motore llama.cpp modificato. Fonti in `AIS:ais/q435/`.

| Meccanismo | Risultato | Limite dell'evidenza |
| --- | --- | --- |
| Checkpoint a 7.582 token | 107,98 → 33,62 s | Una coppia; footprint +9,8%, oltre soglia |
| Stato ricorrente serializzato | 63,1 MiB | Percorso host di llama.cpp |
| Scout senza taglio utile | Circa 520 ms persi | |
| MTP su JSON prevedibile | 40,6 token/s | Non generalizza; peggiora il TTFT |
| Indici QSA diretti, 65.077 token | Buffer Metal 650,02 → 533,19 MiB (−17,97%); 270,28 → 269,24 s | Una coppia; footprint quasi invariato |
| Indici QSA diretti, 130.613 token | 1.221,03 → 889,58 MiB (−27,15%); 576,36 → 568,46 s | Una coppia |

### 2.3 Storico AIS su altri modelli [STORICO-AIS]

Campagne diverse, non sommabili. Fonte principale `AIS:ais/AIS_PRODUCT_MAP.md`.

| Meccanismo | Risultato | Modello o condizione |
| --- | --- | --- |
| Sessione agentica Cline | −30% / −24% / −37% di tempo | Denso 13 turni / MoE 16 / 9B ibrido 16 |
| Riuso ibrido, secondo turno | TTFT 8,3 → 0,85 s | 9B |
| Riuso ibrido, secondo turno | TTFT 27,7 → 2,6 s (cache vanilla 2,1) | 27B |
| System prompt fra sessioni | 18,7 → 1,8 s; 63,4 → 8,0; 39,8 → 4,1; 193 → 20 | Denso; 9B; MoE; 27B |
| Checkpoint su dispositivo | −0,55…−0,75 GB | Ibridi |
| Micro-prefill, primo turno | −13…−20%; MoE −29% | Densi; MoE non Qwen4 |
| Riuso dello scout, 24K | −9,1% / −8,6% di tempo, −260 MiB | Denso, hash uguali |
| Hotset, TPOT a 8K / 24K | −18/−41%; −10/−3. I valori per M-RoPE e ibrido sono ritirati: maschera inerte | Denso; iSWA |
| Relevance fusa nel decode | Costo da 22–42% a 0–8%, Spearman ≥ 0,999999 | Più famiglie |
| Relevance fusa nel prefill delta | 990 → 660 ms (vanilla 858) | |
| N-gram su testo copiato | TPOT −26%; riscrittura −11…−42% | 1,7B; sette classi |
| Edit di file vecchi con protezione solo recente | 2/8 contro 7/8 | Modo agente |

## 3. Profili

`$MODEL_ROOT` è `$SPLASH/install/models/unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M`.

| Profilo | Opzioni del server | Uso |
| --- | --- | --- |
| `P-DEF` | `--max-memory <M> --expert-memory <E>` | Prestazioni come le vede l'utente |
| `P-RIP` | Come sopra, più `--max-context 64K --max-concurrent-requests 1 --verify-rows all` | Identità dei token, correttezza, A/A |
| `P-LUNGO` | `P-DEF` più `--max-context 256K` | W14, solo dopo i precedenti |

`<M>` ed `<E>` si fissano in Fase 0 e da allora sono costanti in tutti i confronti. Il primo avvio usa `--max-memory 20G` ed esperti automatici, soltanto per leggere il piano. Restano predefiniti: KV INT8, stati in cache INT8, stato fp32, `--activations auto`.

## 4. Workload

Temperatura 0 e ragionamento spento, salvo indicazione. **Non è l'uso predefinito**: senza indicazioni Qwen4 ragiona con livello `high`. I workload lo spengono per misurare i meccanismi; W11 e W16 misurano l'uso reale. I testi si congelano in `$ART/workload/` con il loro SHA-256; mai conversazioni private.

| ID | Scenario | Finalità | Strumento |
| --- | --- | --- | --- |
| W01 | Prompt singolo breve | Regressioni generali | `speed.py`, caso breve; `serve1 --sizes 512` |
| W02 | Conversazione append-only | LIVE | `agent --conversations 1`; `drift --turns 40` per la concordanza |
| W03 | Domande sullo stesso documento | Delta reuse | `warm` |
| W04 | Edit dell'ultimo messaggio | Checkpoint | `edit`, turni `regenerate` ed `edit` |
| W05 | Edit di un messaggio iniziale | Invalidazione | `edit`, profondità maggiori |
| W06 | Documenti alternati | Pressione sulla cache | Da scrivere in `$ART` |
| W07 | Riscrittura di codice | Lookup, copia esatta | `speed.py --prompts` con file dedicato |
| W08 | Tool call multiple | Correttezza agentica | Copione della scheda [11](optimizations/11_coding_agent.md); `make test-agent-real` solo con autorizzazione separata |
| W09 | JSON prevedibile | Accettazione alta | `speed.py --prompts` |
| W10 | Testo imprevedibile | Robustezza del draft | `speed.py --prompts`, temperatura 1 |
| W11 | Ragionamento lungo | Decode lungo | `speed.py --thinking on` |
| W12 | Cancellazione e ripresa | Integrità dello stato | `dev/tests/smoke_real.py`, test del motore |
| W13 | Sessioni concorrenti | Isolamento | `agent --conversations 2`, solo `P-DEF` |
| W14 | Contesto lungo realmente riempito | KV e QSA | `speed.py --long-tokens`; `serve1 --sizes` |
| W15 | Memoria limitata | Governatore | `churn` con `--max-memory 18G` |
| W16 | Compiti con risposta verificabile, a livelli `off`, `low`, `high`, `xhigh` e tetti diversi | Ragionamento | Pilota congelato in `$ART/workload/W16.json`, un caso per classe (calcoli, vincoli, lettura di codice, estrazione). Verificatore e campione preliminare in `R-20261229-13-pilota`. Vedi [scheda 13](optimizations/13_thinking.md) |

`speed.py` è `dev/benchmarks/speed.py`; gli scenari sono di `dev/benchmarks/serving/run.py`. `drift` dura 300 turni se non si limita con `--turns`; `run.py` esclude la visione se non si passa `--no-language-only`. Lunghezze per W14: 512, 2K, 4K, 8K, 16K, 32K, 64K, 128K, una alla volta (§9.1 del manuale). A temperatura 1 i singoli output non si confrontano: si confrontano tempi e accettazione su più semi.

## 5. Metriche

| Gruppo | Metrica primaria | Dove si legge |
| --- | --- | --- |
| Primo token | TTFT dal client; scomposizione | `ttft_ms`; `metrics.ttft_parts_ms` |
| Prefill | Token non in cache / TTFT | Client; `prefill_tokens_per_second` |
| Decode | Millisecondi per token dopo il primo | Client per token. Per ciclo B1 isolato, delta `metrics.decode_cycle_ms` / delta `scheduler.decode_batches` |
| Sessione | Tempo totale di tutti i turni | Somma dal client |
| Riuso | Token riusati, motivo dell'arresto | `usage`, `cache.reuse_ends` |
| Stato | Catture, pubblicazioni, ritiri | `cache.*`, `state.*` |
| DFlash2 | Proposti, accettati, accettati per ciclo, righe per ciclo | `metrics.*`, `usage` |
| SSD | Letture di esperti e PLE, scritture della cache | `disk.*`, `streamed_experts`, `streamed_table` |
| Memoria | Footprint fisico, memoria Metal, swapout | `/status`, `vm_stat` |
| Qualità | Token uguali, KL, copie esatte, JSON valido | §11 del manuale |

Le grandezze che `/status` accumula dall'avvio si leggono come differenza fra prima e dopo la richiesta.

## 6. Procedura della Fase 0

Da eseguire **solo dopo l'autorizzazione esplicita dell’utente** per la campagna indicata in [PROSSIMA_SESSIONE.md](PROSSIMA_SESSIONE.md). I passi si fermano al primo fallimento.

### E-00-1 Costruzione pulita

```sh
git -C "$SPLASH" worktree add --detach "$BASE" 9b9c018a
ln -s "$SPLASH/.venv" "$BASE/.venv"
make -C "$BASE" all
make -C "$BASE" verify-build-identity
git -C "$BASE" status --porcelain                       # deve essere vuoto
strings - "$BASE/build/splash" | grep -c SPLASH_LIVE_PREFILL   # deve dare 0
shasum -a 256 "$BASE/build/splash" "$BASE/build/splash.metallib"
```

Il collegamento a `.venv` è ignorato da git e riusa l'ambiente dello stesso commit.

**Attenzione**: l'ambiente è condiviso con `$SPLASH`. `make check` vi installerebbe i requisiti di sviluppo, che oggi mancano, e `make install` agisce sull'installazione del modello [CODICE]: in `$BASE` non si usano senza autorizzazione. `make all`, `make verify-build-identity` e `make check-native-cpu` non toccano l'ambiente; il controllo d'architettura si lancia con `python3 -B dev/tools/check_architecture.py`. Se un comando prova a installare qualcosa, ci si ferma e si riferisce.

### E-00-2 Primo avvio e piano di memoria

Avvio con `--max-memory 20G --max-context 64K --max-concurrent-requests 1`, sotto guardiano, una sola richiesta breve, `/status`, arresto con SIGINT. Si ricavano la quota di esperti in RAM, il budget effettivo, i limiti di contesto, il footprint. Poi, per gradi e solo senza eventi, si valuta un tetto maggiore. **Uscita: valori di `<M>` ed `<E>`.**

### E-14-0 Esperti residenti

Subito dopo E-00-2, stesso guardiano. W01 e W10 a due o tre valori di `--expert-memory` sotto `<M>`, a store stabile. Si annotano `streamed_experts.resident` su `experts`, byte letti e millisecondi per token. Se al valore scelto tutti gli esperti sono residenti, la scheda [14](optimizations/14_expert_streaming.md) si chiude qui. Può correggere `<E>` prima di E-00-3; dopo, `<E>` non cambia più.

### E-00-3 Rumore A/A

Lo stesso binario nei quattro giri R1–R4 di W01, W02 e W03 in `P-RIP`. Forma del comando, dalla radice di `$BASE`:

```sh
.venv/bin/python -m dev.benchmarks.serving.run --tree "$BASE" --commit 9b9c018a \
  --machine other --model unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M --model-root "$MODEL_ROOT" \
  --scenario serve1 --sizes 512,2048,8192 --samples 3 \
  --server-args "$PROFILO" --label serve1-R1 --out "$ART/E-00-3"
.venv/bin/python -m dev.benchmarks.serving.check compare \
  "$ART/E-00-3/serve1-R1" "$ART/E-00-3/serve1-R2" "$ART/E-00-3/serve1-R3" "$ART/E-00-3/serve1-R4"
```

`check.py compare` è scritto per due build diverse. In una prova A/A stampa comunque una riga per metrica con il rumore, poi `FAIL both builds are …`: **quella è l'unica riga FAIL accettabile**. Ogni altra riga FAIL invalida la prova.

Condizioni che `compare` impone e che è facile violare: nessuno usa il Mac durante il giro, nessun altro processo impedisce lo stop del sistema (quindi niente `caffeinate` esterno), nessun processo estraneo occupa la CPU, stesse opzioni e stesse richieste nei quattro giri, un'etichetta nuova per ogni giro.

**Uscita: rumore per metrica.** Se supera il 5% si corregge il metodo prima di proseguire.

### E-00-4 Baseline prestazionale

W01, W02, W03, W04, W05, W07, W09, W10 in `P-DEF`; poi W14 a lunghezze crescenti. W08, W11, W13, W15 e W16 (E-13-0) in una seconda campagna.

### E-00-5 Margini

Dai dati di E-00-4, senza altro codice, si compila il §8.3: quanto costa ciò che ogni scheda vorrebbe eliminare.

### E-00-6 Oracolo numerico, facoltativo

`make test-real` con `ORACLE_ARGS="--ple-memory 198M"`, come prescrive `docs/validate.md` per questo modello, richiede un'installazione nel worktree, quindi un ambiente proprio, ed è un carico pesante: si autorizza a parte. In alternativa W02 con lo scenario `drift` confronta ogni dieci turni la ripresa con un prefill a freddo.

## 7. Guardiano

Collaudato con processi innocui, `R-20261228-00-build`. Si conserva in `$ART/strumenti/`, fuori dai repository, un programma che:

1. verifica le condizioni iniziali (§8.1 del manuale) e prende il lock;
2. avvia il comando ricevuto come processo figlio;
3. campiona ogni 0,5 s le condizioni di §8.2 e le scrive in JSONL;
4. al primo superamento invia SIGINT al figlio, poi SIGTERM e SIGKILL al solo gruppo avviato;
5. controlla che non resti alcun motore e scrive l'esito.

Il server dell'harness vive in un gruppo di processi proprio, ma si arresta quando termina l'harness che l'ha avviato (`SPLASH_APP_PID`) [CODICE]: il guardiano deve comunque verificarlo. Si prova prima con un comando innocuo e soglie artificiali, senza modello. Riferimenti di progetto: `AIS:ais/q435/guard.py` e `AIS:ais/q435/thermal.py`, da rileggere e non da eseguire.

## 8. Risultati

### 8.1 Configurazione fissata

| Voce | Valore | Rapporto |
| --- | --- | --- |
| SHA-256 di binario e metallib | [MISURA-SPLASH] `56f11e52d1dcd1aeaa92bb31926e39eb41a5f3ea5086e87d0e7637a75ac4f43c` e `43721fbac1d94fc55361c1d5b3617f0cdd75a05a942812c0d2978794ac8061e4` | `R-20261228-00-build` |
| `<M>` e `<E>` | [MISURA-SPLASH] 20G e 10G, PLE 198M | `R-20261228-14-esperti` |
| Esperti in RAM | [MISURA-SPLASH] 5601 su 10240 a store stabile | `R-20261228-14-esperti` |
| Contesto servito | [MISURA-SPLASH] limite iniziale 65536, limite predefinito dichiarato 1048576, riempimento lungo non misurato | `R-20261228-00-memoria` e `R-20261228-14-esperti` |

### 8.2 Prestazioni e rumore

| Workload | Metrica | Mediana | Min–max | Rumore A/A | Rapporto |
| --- | --- | ---: | ---: | ---: | --- |
| W01 | TTFT, ms/token | non misurato | non misurato | [MISURA-SPLASH] 0,36% e 0,80% P-RIP | `R-20261228-00-rumore` |
| W02 | Tempo di sessione, TTFT per turno | non misurato | non misurato | inconcludente | `R-20261228-00-rumore` e `R-20261228-00-ripresa` |
| W03 | TTFT del suffisso | non misurato | non misurato | inconcludente | `R-20261228-00-warmter` |
| W04–W05 | TTFT dopo l'edit, token ricalcolati | non misurato | | | |
| W07, W09, W10 | ms/token, accettati per ciclo | non misurato | | | |
| W14 | TTFT e ms/token per lunghezza | non misurato | | | |

[MISURA-SPLASH] `R-20261228-00-funzioni` • P-DEF funzionale, W07 copia esatta 3/3, W09 JSON puro 0/3 per delimitatori Markdown. Nessun tempo ammesso alla baseline.

[MISURA-SPLASH] `R-20261228-00-correttezza` • W09 con schema 3/3. In P-RIP W07 diretto 0/3 a caldo per formato di stato, copia del campo JSON 7/7 incluse le riprese. W08 simulato 3/3, W12 reinvio uguale al controllo a freddo.

[MISURA-SPLASH] `R-20261228-00-prefissi` • W07 con solo schema 24/24 sul testo singolo. Testi aggiuntivi 12/24 liberi, 9/24 con solo schema, 18/24 con ingresso e uscita JSON.

### 8.3 Margini per scheda

Approfondimenti del 29 dicembre in `R-20261229-05-moe`, `R-20261229-13-pilota`, `R-20261229-04-qsa`, `R-20261229-07-hotset`, `R-20261229-10-cicli`. Nessun nuovo tempo ammesso.

Valutazione parziale di tutte le schede in `R-20261228-00-margini`.

| Scheda | Costo eliminabile | Come si ricava | Valore |
| --- | --- | --- | --- |
| 01, 02 | TTFT di un turno append-only oltre al prefill dei soli token nuovi | W02 contro un prefill della stessa lunghezza dei token nuovi | non misurato |
| 03 | Token ricalcolati fra stato e KV dopo un edit | W04, W05, `kv_without_state` | [MISURA-SPLASH] `R-20261228-00-correttezza` • W04 nessun evento, W05 3 eventi da 32 token. Tempo non misurato |
| 04, 07 | Quota GPU di punteggio e selezione QSA | `dev/benchmarks/decode_profile.mm`, in esecuzione separata | non misurato |
| 05 | Quota del prefill negli strati superiori | Profilo per strato a 8K e 32K | non misurato |
| 08 | KV residente a contesto lungo | W14, `/status` | non misurato |
| 10 | Accettati per ciclo e costo per riga | W07, W09, W10 | [MISURA-SPLASH] `R-20261229-10-cicli` • Conteggi parziali, costo per riga non misurato |
| 11 | Quota della sessione spesa in prefill | W02, W08 | non misurato |
| 13 | Token di ragionamento oltre il punto in cui la risposta è già giusta | W16, curva dei tetti | non misurato |
| 14 | Attese per esperti non residenti | Traccia sincronizzata proposta in `R-20261229-14-attese` | non misurato |
