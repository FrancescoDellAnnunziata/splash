# 08 — Compact KV

| Voce | Valore |
| --- | --- |
| Stato | ⚫ Sospeso: dipende da 07 e da un bisogno dimostrato |
| Priorità · Fase | P3 · 6 |
| Livello di correttezza | L0 per lo storage; L2 se si elimina contesto |
| Dipende da | 07, misura della KV residente |
| Riferimenti verificati | Splash `9b9c018a`, AIS `2bdad83cf` |

Etichette, soglie e gradini: [manuale](../AIS_SPLASH_OPERATIVITA.md).

## Obiettivo

Ridurre la memoria occupata dalla KV nelle conversazioni lunghe.

## In AIS [STORICO-AIS]

- Dopo l'eviction le celle superstiti si compattano, se la densità scende abbastanza.
- Su ibridi e MoE la compattazione generale è disattivata dalla policy (`AIS:ais/src/ais_omni_policy.hpp:125`).
- Su Qwen4 resta aperto un problema di correttezza con celle condivise e blocchi QSA che finiscono a metà intervallo: AIS vieta qualunque compattazione fisica finché il test KV dedicato non passa.
- KV Q8: risparmio sotto 1 GiB su Qwen4.

## In Splash oggi [CODICE]

La compattazione senza perdita esiste già in altre forme:

| Meccanismo | Effetto |
| --- | --- |
| KV INT8 predefinita | 11.040 B/token [UPSTREAM] |
| `--kv-format nvfp4` | 6.400 B/token, −42% [CALCOLO] |
| Estensioni a crescita e rilascio | Memoria presa e restituita a blocchi (`runtime/engine/KvCache.cpp`) |
| Condivisione dei prefissi | Una sola copia per prefisso comune |
| Spill su SSD | La KV fredda esce dalla RAM, l'indice QSA resta (`runtime/model/KvBlockCache.cpp`) |

| Contesto | INT8 | NVFP4 | Differenza |
| ---: | ---: | ---: | ---: |
| 32K | 345 MiB | 200 MiB | 145 MiB |
| 64K | 690 MiB | 400 MiB | 290 MiB |
| 128K | 1.380 MiB | 800 MiB | 580 MiB |
| 256K | 2.760 MiB | 1.600 MiB | 1.160 MiB |

Tutto [CALCOLO]: 1.024 token per K, byte per token × token / 2^20.

**Conseguenza**: sotto 128K la soglia di 1 GiB è fuori portata, perché a 128K l'intera KV INT8 vale 1,35 GiB. La scheda ha senso solo da 256K in su, dove il passaggio a NVFP4 supera già la soglia da solo.

## Perché la compattazione fisica non va bene qui

1. La tabella delle pagine presume posizioni logiche contigue.
2. Un blocco condiviso è identificato dal prefisso completo: toglierne token ne invalida l'identità.
3. L'indice QSA riferisce blocchi di 4 token a posizioni fisse.
4. Lo stato ricorrente ha comunque assorbito i token tolti: KV e stato racconterebbero storie diverse.

## Varianti, in ordine

| Variante | Idea | Livello | Condizione |
| --- | --- | --- | --- |
| CKV-0 | Misura: KV residente, versata e condivisa da 32K a 256K | — | W14 eseguito |
| CKV-A | Usare NVFP4 su questo Mac: tempo, qualità, accettazione del draft | L2 | CKV-0 mostra pressione |
| CKV-B | Versare prima su SSD i blocchi mai scelti dalla QSA | L0 | Segnale REL-A disponibile |
| CKV-C | Rimozione logica di intervalli | L2 | Esclusa finché le altre non falliscono |

CKV-B è l'erede più naturale dell'idea AIS: sposta la memoria secondo la rilevanza **senza perdere informazione**.

## Invarianti e DFlash2

Test KV obbligatorio del [manuale](../AIS_SPLASH_OPERATIVITA.md) §11.2 prima di ogni modifica. Con NVFP4 il draft resta nel proprio formato, ma il target verifica con valori diversi: si misura l'accettazione.

## Generalizzazione

CKV-A vale per tutti; CKV-B solo per i target con blocchi selezionati, gli unici la cui KV può essere versata.

## Misure

- **Workload**: W14 fino a 256K in `P-LUNGO`, W06, W15.
- **Metriche primarie**: footprint, KV residente, `kv_spill`, millisecondi per token, byte letti da SSD.

## Accettazione e abbandono

- **Accettazione**: −1 GiB di footprint a parità di contesto, regressioni entro soglia, zero errori di stato.
- **Abbandono**: la KV non è mai il conto che causa pressione, oppure NVFP4 basta: si chiude con una raccomandazione d'uso.

**Rollback**: per CKV-A si toglie l'opzione. La cache persistente è legata al formato: si usa sempre una directory di prova.

## Esperimenti

| ID | Scopo | Stato | Rapporto |
| --- | --- | --- | --- |
| E-08-0 | CKV-0 | Sospeso fino alla Fase 6 | — |
