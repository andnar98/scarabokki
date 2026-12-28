# Skiribokki

Il telefono senza fili disegnato, per giocare tra amici dal telefono.
(Prima si chiamava Scarabokki: il progetto Firebase, l'indirizzo del sito e il repository
GitHub hanno ancora il vecchio nome, e va bene così.)

## Pubblicare il gioco

Ogni modifica salvata sul branch `main` viene pubblicata da sola su
https://scarabokki-208a6.web.app (GitHub Actions, file `.github/workflows/firebase-hosting-merge.yml`),
ma solo se i test automatici passano: se uno fallisce, il sito resta alla versione precedente.

Le regole del database (`database.rules.json`) non si pubblicano da sole. Quando cambiano,
dal Terminale del Mac dentro questa cartella:

```
npx firebase-tools deploy --only database
```

## Cosa c'è dentro

- `public/index.html` schermate e stile
- `public/app.js` il gioco: home, stanza, turni, timer e collegamento dei pulsanti
- `public/state.js` lo stato della stanza condiviso da tutte le parti (giocatori, capo, avatar)
- `public/config.js` impostazioni del gioco e idee per le frasi
- `public/store.js` cosa ricorda il telefono (nome, ultima partita, copie di sicurezza)
- `public/reveal.js` gli album finali e l'immagine da condividere
- `public/tools.js` la barra degli strumenti di disegno
- `public/game.js` regole pure del gioco (chi lavora su quale album, fine del turno, album finali)
- `public/draw.js` foglio da disegno: tratti, secchiello, zoom
- `public/ui.js` pezzi d'interfaccia condivisi: schermate, messaggi, conferme, vibrazione
- `public/album.js` immagine dell'album da salvare
- `public/net.js` collegamento a Firebase
- `tests-rules/` test delle regole del database: girano solo su GitHub, nell'emulatore di Firebase, ogni volta che cambiano le regole
- `tests/` test automatici (dal Terminale, dentro questa cartella: `npm test`)
- `eslint.config.js` controllo del codice: nomi mancanti o inutilizzati (`npm run lint`)
- `database.rules.json` chi può leggere e scrivere cosa nel database
- `firebase.json`, `.firebaserc`, `.github/workflows/` configurazione per la pubblicazione
