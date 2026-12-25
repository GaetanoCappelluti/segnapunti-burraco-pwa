# Segnapunti Burraco — PWA

Cartella pronta da pubblicare su un hosting statico HTTPS.

## Deploy
Carica **tutto il contenuto di questa cartella** nella directory pubblica del sito, mantenendo `index.html`, `manifest.webmanifest`, `service-worker.js` e `icons/` allo stesso livello relativo.

## Installazione
- Android/Chrome: apri l’indirizzo HTTPS e tocca **Installa app**.
- iPhone/iPad: apri l’indirizzo in Safari, **Condividi → Aggiungi alla schermata Home**.
- Dopo il primo caricamento l’app funziona offline.
- I punteggi restano nel `localStorage` del browser/dispositivo con chiave originale `burraco_v1`.

## Limite importante
Aprendo `index.html` da file locale o estraendo solo lo ZIP sul telefono, il browser non può installare la PWA né attivare il service worker. Serve HTTPS, oppure `localhost` per sviluppo.

## Aggiornamenti
Quando pubblichi una nuova versione, cambia `CACHE_VERSION` in `service-worker.js`. L’app mostra il pulsante **Aggiorna** e ricarica solo dopo la conferma dell’utente.
