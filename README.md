# Progetto elettrico

PWA statica in italiano (una pagina, nessuna dipendenza, funziona offline) per progettare l'impianto elettrico di una casa: pianta con le misure, scatole, tubi, fili e collegamenti.

## File

- `index.html`: l'app completa (HTML, CSS e JavaScript)
- `manifest.webmanifest`, `icon-*.png`: installazione sul telefono
- `sw.js`: uso senza internet
- `.nojekyll`: serve i file così come sono su GitHub Pages

## Come funziona

1. **Pianta**: stanze, muri e porte con le misure in metri.
2. **Impianto**: scatole, derivazioni, luci e tubi, a mano o proposti stanza per stanza. I fili si calcolano da soli (deviatori e invertitori compresi).
3. **Controlli**: gli errori, dove sono e un tasto per correggerli.
4. **Consegna**: tavola PDF in scala (A4 o A3), materiali, schema del quadro, modalità cantiere.

## Dati

Restano nel browser (`localStorage`, chiave `impianto-fili-archivio`), nessun server. Un progetto si passa a un altro dispositivo con "Invia il progetto".

## Aggiornamenti

A ogni modifica di `index.html` aumenta il numero di `CACHE` in `sw.js`.
