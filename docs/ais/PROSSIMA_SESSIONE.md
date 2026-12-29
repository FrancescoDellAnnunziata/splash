# Ripresa AIS → Splash in una nuova chat

## Messaggio pronto da incollare

> Riprendiamo AIS → Splash in `$HOME/Desktop/splash`, branch `mie-modifiche`. Rispondi in italiano. Leggi integralmente docs/ais/STATUS.md e docs/ais/PROSSIMA_SESSIONE.md, poi segui le letture e le direttive del 29 dicembre 2026. Consulta docs/ais/README.md per l’archivio esterno. Riparti da D-026, D-027 e dalla bozza R-20261229-14-cache, E-14-9. Verifica statica già conclusa. Concorda adattamento e collaudo offline del runner esterno, poi separatamente la campagna e la deroga di fase. Non rifare le prove concluse. W02 sospeso, W03 solo su accordo. AIS in sola lettura, build principale escluso, protocollo hardware obbligatorio. Concorda prima campagne con modello e modifiche al motore. Mantieni aggiornata la documentazione. Nessun commit o pubblicazione senza autorizzazione.

## Piano del 29 dicembre 2026

Leggere [manuale](AIS_SPLASH_OPERATIVITA.md), [baseline](BASELINE.md), [decisioni](DECISIONI.md), [roadmap](ROADMAP.md), [copertura AIS](COPERTURA_AIS.md), [guida ai rapporti](README.md), rapporti locali pertinenti e schede coinvolte. Eseguire i controlli di apertura del manuale. Un obiettivo per sessione.

**Scheda 14, analisi offline conclusa.** Leggere `R-20261229-14-attese` e D-022. G0 inconcludente. Non ripetere E-14-0 o E-14-1. Profilazione e qualsiasi modifica richiedono accordo preventivo.

**Prossimo passo · scheda 14.** Leggere E-14-9 (`R-20261229-14-cache`), seguito di E-14-8 (`R-20261229-14-progetto`). Il server supporta il flag. I runner storici non lo espongono e aa forza P-RIP. Concordare il nuovo script esterno e il collaudo senza modello. Conservare invariati strumenti storici e guardiano. Nessun benchmark autorizzato. Prima della campagna fissare comandi e digest e ottenere conferma fisica, autorizzazione e deroga esplorativa. Ordine proposto W10 A/A, W01 identità, W10 ABBA. Nessuna replica di E-14-7.

**Analisi completate, misure aperte** in ordine di priorità dopo la scheda 14

1. `R-20261229-05-moe` • MP-0, righe FFN evitabili. Tempi per strato e margine netto mancanti. W14 rinviato.
2. `R-20261229-13-pilota` • Verificatore e generatore offline. Prima di W16 conservare finish_reason e DONE, collaudare la raccolta e concordare il pilota. Il runner attuale tratta solo quattro casi.
3. `R-20261229-04-qsa` e `R-20261229-07-hotset` • Profilo separato e verifica dello spill. Il W14 ordinario non soddisfa la lunghezza di uscita di HOT-0.
4. `R-20261229-10-cicli` • Pannello parziale. Usare D-023. Non riciclare i tempi dei test funzionali.

## Baseline e chiusura

W02 resta sospeso secondo D-020. W03 richiede una nuova campagna completa autorizzata, senza riuso dei giri invalidati. Recuperare entrambi prima di chiudere la Fase 0. W14 rinviato e W16 da concordare separatamente. Conservare i controlli di rumore e sicurezza del manuale.

I comandi precedenti e i limiti per avvio sono in `$ART/documentazione/PROSSIMA_SESSIONE.md`. Verificare sempre runner, parametri e limiti prima di proporre un nuovo piano. Le prove W07 e W09 con e senza schema restano distinte in BASELINE §8.

Seguire il manuale §§15–16. Salvare i rapporti esternamente secondo D-027. Aggiornare in Git sintesi, ID delle prove, decisioni, esiti negativi e prossimo passo.
