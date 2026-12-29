# AIS → Splash

Per riprendere il lavoro leggere [stato](STATUS.md), [piano e prompt](PROSSIMA_SESSIONE.md) e [manuale operativo](AIS_SPLASH_OPERATIVITA.md). La [roadmap](ROADMAP.md) indica le priorità. La [baseline](BASELINE.md) raccoglie i risultati, i limiti e le misure ancora aperte.

## Scheda 14

La [scheda sugli esperti](optimizations/14_expert_streaming.md) è in preparazione. E-14-9 propone di confrontare `--expert-file-cache off` e `on` sul build isolato. Il flag è disponibile nel server. Il runner esterno richiede un adattamento da concordare. La proposta prevede W10 A/A per il rumore, W01 per l’identità e W10 ABBA per il costo di decode. Nessun risultato prestazionale disponibile. Il confronto valuta la politica di cache e lascia aperta la quota di tempo attribuibile all’SSD.

## Archivio locale

Per [D-027](DECISIONI.md) i rapporti rimangono fuori da Git. Su questo Mac `$ART` indica `$HOME/Desktop/AIS-Splash-artefatti`. Ogni ID di rapporto corrisponde a un file Markdown, per esempio `$ART/documentazione/reports/R-20261229-14-cache.md`.

- In `$ART/documentazione/reports/` conservare indice README, modello, rapporti e checksum. Prima di ogni prova compilare domanda, configurazione e criteri di arresto. Annotare i risultati durante la prova e aggiornare l’indice alla chiusura.
- I documenti accanto alla cartella dei rapporti sono copie storiche del 29 dicembre 2026. Le direttive correnti restano in Git. Il manifest `SHA256-20261229` fotografa i file al trasferimento. L’indice e le bozze possono cambiare successivamente.
- In Git aggiornare stato, schede, [decisioni](DECISIONI.md) ed [esperimenti scartati](ESPERIMENTI_SCARTATI.md) con ID, esito, limiti e prossimo passo. Conservare log, campioni grezzi e comandi di campagna solo in `$ART`.

Su un altro computer il clone contiene le sintesi. Per verificare una prova o riprendere una campagna occorre recuperare separatamente il relativo archivio. Segnalare le evidenze mancanti ed evitare repliche automatiche.
