# Calendario condiviso Pigliamosche

Il sito https://pigliamosche.pages.dev resta su Cloudflare Pages e D1. Questo repository NON distribuisce il sito: `pigliamosche/live-plan.json` è soltanto una casella di ingresso autenticata tramite GitHub. Il Worker Cloudflare legge quel file ogni cinque minuti e riporta gli appuntamenti confermati nel database del portale.

## Un solo inserimento

Riccardo comunica qui, nella chat “Automatizzare programmazione social”, giorni, orari, giochi e dettagli delle live. La chat aggiorna il JSON con gli strumenti ufficiali GitHub, senza segreti, quindi verifica l'importazione sul portale. Il programma grafico legge solo il calendario effettivo del portale e consegna il PNG e i testi tramite Saiu Telegram Bridge, conservando il template esistente. Nessuna pubblicazione social automatica.

Fonte finale: `GET https://pigliamosche.pages.dev/api/schedule?week=AAAA-MM-GG`, dove la data è il lunedì. La risposta contiene settimana, timezone Europe/Rome, revision ed events. I video YouTube arrivano dal collegamento ufficiale già esistente; le live dal JSON o dalla Regia. Escludere Shorts e status cancelled dalle grafiche. YouTube: thumbnailUrl ufficiale. Twitch: immagini dedicate, mai miniature YouTube. Rileggere revision prima dell'invio: se diversa, rigenerare con i dati aggiornati. Se la fonte non risponde, segnalare il problema senza inventare o riusare orari obsoleti.

## Scrittura del JSON

- Schema radice: `schemaVersion: 1`, `timezone: "Europe/Rome"`, `events: []` (massimo 100).
- Campi evento: id, revision, expectedVersion, confirmed, title, date, time, status; opzionali description, showId, timePrecision.
- id: identificativo stabile a-z, 0-9 e trattini, massimo 80 caratteri. Non cambiarlo per spostare o correggere un evento.
- revision: intero positivo; 1 all'inizio, aumentare per ogni correzione.
- expectedVersion: 0 per nuovo evento; per le correzioni leggere la version attuale dal portale. L'id nel portale è `liveplan-` seguito dall'id del JSON.
- confirmed deve essere true. Scrivere solo giorni/orari confermati da Riccardo. Nessuna ricorrenza implicita.
- date: AAAA-MM-GG; time: HH:MM, sempre orario italiano; timePrecision: exact (predefinito) o approximate se dichiarato da Riccardo.
- status: scheduled oppure cancelled. Per annullare inviare lo stesso id con revision aumentata e expectedVersion corrente. L'assenza nel file NON elimina eventi dal sito.
- showId: id effettivo di una saga pubblicata nel portale, oppure omettere. show-spiderman e show-valhalla sono disponibili.
- Leggere il file e il suo SHA prima di modificarlo; preservare eventi non interessati. Una revisione riutilizzata con contenuti diversi è respinta. Un valore expectedVersion superato protegge le modifiche manuali in Regia.
- Il file è pubblico: esclusivamente dati destinati al palinsesto, mai password, token, appunti riservati o altri dati personali.
- Dopo la scrittura attendere la lettura Cloudflare (circa cinque minuti, oltre a eventuali ritardi di cache GitHub), poi verificare in /api/schedule gli stessi id, giorni e orari. Non dichiarare sincronizzato prima del controllo. In caso di conflitto rileggere il calendario e applicare solo le nuove istruzioni esplicite di Riccardo.

La Regia rimane utilizzabile manualmente anche senza ChatGPT. Il JSON trasmette modifiche; il database del portale è la fonte finale. Non sostituire il contenuto della tabella Supabase calendar_days del vecchio progetto.
