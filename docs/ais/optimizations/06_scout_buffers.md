# 06 — Riutilizzo dei buffer scout

| Voce | Valore |
| --- | --- |
| Stato | ⚫ Sospeso: dipende da 05 |
| Priorità · Fase | P2 · 5 |
| Livello di correttezza | L0: riguarda solo la memoria |
| Dipende da | 05 (almeno MP-1) |
| Riferimenti verificati | Splash `9b9c018a`, AIS `2bdad83cf` |

Etichette, soglie e gradini: [manuale](../AIS_SPLASH_OPERATIVITA.md).

## Obiettivo

Eseguire scout e ripresa senza un buffer in più per ogni stadio.

## In AIS [STORICO-AIS]

- Gli stadi riusano il buffer dello scout, ormai morto, invece di allocarne un terzo (`AIS_MP_REUSE_SCOUT`, `AIS:ais/src/ais_snapkv_infer.hpp:1945`).
- Hash identici; −160…−190 MiB a 24K; sul denso −9,1% e −8,6% di tempo.
- Qualificato su altri modelli, con più stadi e copie host che in Splash non esistono.

## In Splash oggi [CODICE]

L'idea generale è già il principio delle arene: `TargetPhase` (`runtime/model/RuntimeArenas.hpp:261`) sovrappone nella stessa regione le memorie di GDN, attenzione e FFN, che non vivono mai insieme. I tensori che attraversano gli strati sono `Carried`; quelli transitori condividono il resto. Le maschere e i punteggi QSA riusano a loro volta quella memoria.

**Finché non esiste un micro-prefill, non c'è alcun buffer scout da riusare.** La scheda è un requisito di progetto della 05, non un lavoro autonomo.

## Regole per un'eventuale scheda 05

1. Nessun trasferimento verso l'host: selezione e compattazione restano sulla GPU.
2. Il confine largo, 8.192 valori per riga, si tratta **a gruppi**: non si conserva l'intero prompt. A 2.048 righe costa 32 MiB in bf16 [CALCOLO].
3. La compattazione delle righe avviene sul posto, in ordine crescente, dentro il tensore `Carried`: la destinazione non supera mai la sorgente.
4. Ogni tensore letto dopo la propria fase si dichiara persistente. Leggere una regione transitoria riusata dà valori sbagliati **senza errori**.
5. La memoria aggiuntiva entra nel piano (`runtime/engine/StreamedMemoryPlan.cpp`) e non si alloca in servizio.

## Varianti

| Variante | Idea | Condizione |
| --- | --- | --- |
| BUF-0 | Inventario dei tensori vivi al confine K per la variante scelta in 05 | MP-1 avviata |
| BUF-A | Compattazione sul posto nel tensore `Carried` | MP-3 o MP-4 oltre G2 |

## Invarianti e DFlash2

I tensori di cattura per il draft sono vivi fino alla fine del comando: non sono riutilizzabili. La finestra finale di 2.048 righe si copia prima di qualunque compattazione.

## Generalizzazione

Dipende solo dal layout delle arene, quindi vale per ogni famiglia della stessa struttura.

## Misure

Picco dell'arena di prefill nel piano di memoria, `phys_footprint_bytes`, tempo di compattazione, output identici con e senza riuso. Validazione Metal dove il sistema la consente (`docs/validate.md`).

## Accettazione e abbandono

- **Accettazione**: output identici; picco del buffer −10% o più rispetto a una 05 senza riuso; tempo non peggiore.
- **Abbandono**: 05 chiusa → 🔴 «già coperta dalle arene a fasi».

**Rollback**: revert insieme alla scheda 05.

## Esperimenti

| ID | Scopo | Stato | Rapporto |
| --- | --- | --- | --- |
| E-06-0 | BUF-0 | Sospeso | — |
