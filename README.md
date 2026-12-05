# Graveyard Killer con Codex e Notion

Guida in italiano per organizzare i post salvati da telefono usando Codex su macOS e un archivio Notion esistente. Il progetto originale e il supporto Codex sono di [Graveyard Killer](https://github.com/andreadorizza/graveyard-killer). Questa raccolta documenta una configurazione e il suo collaudo.

## Passaggi documentati

| Passaggio | Operazione | Esito registrato |
| --- | --- | --- |
| 1 | Individuare in Notion l’archivio dei post, le categorie, i tag e le impostazioni. | Archivio esistente individuato. |
| 2 | Aprire la cartella di lavoro locale in Codex e preparare il progetto a partire dalla repository originale. | Preparato un avviatore locale per installazione e prova. Il relativo sorgente non è incluso. |
| 3 | Verificare che il connettore legga l’archivio esistente e riutilizzarne la struttura. | Collegamento verificato senza creare una seconda raccolta. |
| 4 | Preparare le dipendenze per leggere un reel di prova. | Il tentativo di installare yt-dlp si è fermato per un limite di rete. |
| 5 | Elaborare un reel, compilare la scheda e controllare il risultato in Notion. | Collaudo completo ancora da eseguire. |
| 6 | Predisporre il riordino giornaliero e un riepilogo dei contenuti utili. | Riordino messo in pausa quando l’ambiente di esecuzione non aveva accesso alla cartella locale. |

## Riprodurre la configurazione

1. Aprire Codex sul Mac destinato al riordino. Verificare che Python 3 sia disponibile con `python3 --version`.
2. Seguire la [procedura Codex del progetto originale](https://github.com/andreadorizza/graveyard-killer/blob/main/plugin/skills/graveyard-killer/references/codex.md#install) per installare le due skill e collegare Notion. Se il collegamento è già presente, verificarne l’accesso prima di riconfigurarlo.
3. Aprire una nuova chat Codex. Avviare il setup con il primo prompt in [PROMPT.md](PROMPT.md). Individuare la raccolta esistente e verificare la corrispondenza dei campi prima di effettuare scritture.
4. Dal menu Condividi del telefono salvare in Notion un post di prova consultabile. Verificare che abbia un URL e che sia riconoscibile tra gli elementi da elaborare.
5. Sul Mac eseguire il secondo prompt. Controllare che il riassunto descriva effettivamente il contenuto, che categoria e tag siano utili e che il secondo passaggio sullo stesso URL lasci una sola scheda. Se manca yt-dlp, completare l’installazione seguendo il setup originale da un ambiente con rete disponibile e ripetere sullo stesso elemento.
6. Dopo il collaudo, configurare il riordino giornaliero dalla vista delle attività pianificate di Codex nella stessa cartella locale. Scegliere un orario in cui il Mac è acceso, attivo e con l’app aperta. Avviare una prima esecuzione manuale dalla pianificazione e controllare l’esito in Notion.

## Utilizzo dopo il collaudo

Il riordino tratta i nuovi video, audio e testi. Il riepilogo settimanale può suggerire un esercizio tratto dai salvataggi. Ricerca, importazione di vecchi salvataggi e aggiornamento delle preferenze si possono richiedere separatamente. Prima di importare un gruppo di vecchi link, provare la deduplicazione su un solo elemento. Queste funzioni facevano parte del flusso previsto; la prova locale documentata si è fermata al punto 4.
