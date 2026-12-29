# 04 — Relevance fusa nei kernel Metal

| Voce | Valore |
| --- | --- |
| Stato | 🔵 In analisi |
| Priorità · Fase | P1 · 4 |
| Livello di correttezza | L0: misurare non deve cambiare gli output |
| Dipende da | 09, 10; baseline W14 |
| Riferimenti verificati | Splash `9b9c018a`, AIS `2bdad83cf` |

Etichette, soglie e gradini: [manuale](../AIS_SPLASH_OPERATIVITA.md).

## Obiettivo

Sapere quali parti del contesto il modello usa davvero, a costo quasi nullo. **La relevance da sola non accelera nulla**: vale solo se una scheda che la consuma (05, 07, 08) porta un guadagno.

## In AIS [STORICO-AIS]

- Il kernel di attenzione accumula la massa per posizione mentre calcola il softmax, invece di eseguire un sottografo separato (`AIS:src/llama-graph.cpp:3322`, `AIS:ggml/src/ggml-metal/kernels/fa_common.metal:64`).
- Costo della cattura in decode da 22–42% a 0–8%; Spearman ≥ 0,999999 con il sottografo; prefill delta 990 → 660 ms.
- Qualificata su altre famiglie, non su Qwen4.
- **Limite noto sugli ibridi**: solo uno strato su quattro alimenta il segnale. Su Qwen3.5-9B i tagli a stadi basati su di esso perdono fatti: 9/12 e 11/12 contro 12/12 del solo scout. Qwen4-35B ha la stessa proporzione, 10 strati su 40.

## In Splash oggi [CODICE]

Oltre 512 blocchi completi, circa 2.048 token, ogni strato di attenzione di Qwen4 calcola già:

| Segnale | Contenuto | Dove |
| --- | --- | --- |
| `qsaScores` | Punteggio dell'indexer per riga e blocco | `runtime/model/Qwen4ExpTarget.cpp:568` |
| `qsaMask` | Un bit per blocco scelto, 512 per riga | `runtime/model/Qwen4ExpTarget.cpp:579` |
| Liste di blocchi | Unione delle righe di un gruppo | `ops::PagedAttention::addBlockLists` |

Entrambi i buffer sono transitori: `runtime/model/Qwen4Steps.cpp:252` ne riusa la memoria. Vanno letti nella fase giusta o copiati.

Sotto i 2.048 token, e sulle famiglie che leggono tutta la KV, questi segnali non esistono.

## Tre segnali possibili

| Segnale | Definizione | Costo atteso | Limite |
| --- | --- | --- | --- |
| REL-A | Quante righe e strati hanno scelto il blocco, dalle maschere | Minimo: conteggio di bit | Binario: non distingue il primo blocco dal cinquecentododicesimo |
| REL-B | Punteggi dell'indexer aggregati | Basso | Scala diversa fra strati e teste |
| REL-C | Massa di attenzione dal softmax dei kernel | Alto: modifica dei kernel in ogni formato | L'unico adatto alle famiglie dense |

[IPOTESI] REL-A basta per i consumatori previsti su Qwen4 (D-011). Va falsificata prima di toccare qualunque kernel di attenzione.

## Varianti, in ordine

| Variante | Idea | Interviene su | Rischio |
| --- | --- | --- | --- |
| REL-0 | Cattura diagnostica delle maschere in uno strumento separato, senza toccare il servizio | `dev/benchmarks/`, `dev/tests/` | Basso |
| REL-A | Accumulatore per blocco, letto dal consumatore a fine comando | Dopo `addBlockLists`, un kernel in `runtime/metal/kernels/shared/block_indexer.metal` | Medio |
| REL-B | Come sopra, dai punteggi | Stesso punto | Medio |
| REL-C | Accumulo della massa nel softmax a pagine | `runtime/metal/kernels/common/paged_attention_tile.h` | Alto: precisione, molte varianti di kernel |

Per REL-C serve la normalizzazione corretta fra split: ogni split conosce solo il proprio massimo e la propria somma, quindi la massa finale si ottiene solo dopo la riduzione. AIS registra punteggi scalati e massimi per la stessa ragione.

## Validazione del segnale

1. Riferimento: attenzione completa calcolata fuori linea su contesti da 4K e 8K.
2. Metriche: correlazione di rango per blocco; richiamo dei blocchi che contengono la risposta in prompt con fatti noti.
3. **Prova decisiva**: fatti depositati in turni precedenti, rilevanti solo per la domanda successiva. È il caso che ha fatto fallire AIS sugli ibridi.
4. Confronto con due baseline banali: blocchi più recenti; blocchi scelti dall'ultima riga. Se il segnale non le batte, si scarta.

## Invarianti e DFlash2

- Output bit-identici con e senza accumulatore, in `P-RIP`.
- In verifica le righe rifiutate non devono contare: l'accumulo avviene dopo l'accettazione o si pesa per riga trattenuta.
- Le righe dell'albero hanno maschere proprie (`rowMasks`): non si sommano come righe indipendenti.
- Nessun hazard Metal: barriera fra scrittura della maschera e lettura.

## Generalizzazione

REL-A e REL-B valgono per i target con indexer QSA: Qwen4-35B-A3B e Qwen3.8-Flash-Next. REL-C coprirebbe le famiglie senza QSA, dove l'hotset non si sovrappone a nulla (limiti nella scheda [07](07_hotset.md)), ma si affronta solo se esiste un consumatore dimostrato.

## Misure

- **Workload**: W14 da 8K a 64K, W11, prompt con fatti noti.
- **Metriche primarie**: costo della cattura su prefill e decode; qualità del segnale.
- **Profilo**: `dev/benchmarks/decode_profile.mm` per le pipeline `block_indexer_score*` e `block_indexer_select*`, in esecuzioni separate.

## Accettazione e abbandono

- **Accettazione del segnale**: costo ≤ 1% su prefill e decode; output identici; supera entrambe le baseline banali.
- **Accettazione della scheda**: solo insieme a un consumatore che supera le soglie.
- **Abbandono**: REL-A e REL-B non superano le baseline, oppure 05 e 07 si chiudono senza richiederla.

**Rollback**: revert; nessun formato cambia.

## Esperimenti

| ID | Scopo | Stato | Rapporto |
| --- | --- | --- | --- |
| E-04-0 | Quota GPU di punteggio e selezione, W14 | Pipeline di selezione identificate. Misura da eseguire | `R-20261229-04-qsa` |
| E-04-1 | REL-0 contro riferimento e baseline banali | Da eseguire, Fase 4 | — |
