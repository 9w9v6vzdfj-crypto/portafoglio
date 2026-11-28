# Schema Fili Impianto

PWA statica (una pagina, nessuna dipendenza, funziona offline) per disegnare scatole e tubi corrugati di un impianto elettrico e capire **quali fili infilare e come collegarli**.

> Questo repository ospitava in precedenza un tracciatore spese; l'app è stata sostituita mantenendo lo stesso link.

## File

- `index.html` — l'app completa (HTML + CSS + JS in un unico file)
- `manifest.webmanifest` — manifest PWA (percorsi relativi `./`)
- `sw.js` — service worker (cache `schema-fili-v1`) per l'uso offline
- `icon-180.png`, `icon-192.png`, `icon-512.png`, `icon-512-maskable.png` — icone
- `.nojekyll` — serve i file così come sono su GitHub Pages

## Funzioni principali

- Disegno di quadro, scatole, punti luce e tubi corrugati su un foglio a quadretti.
- Per ogni tubo i fili da infilare, per ogni scatola i collegamenti; stima del materiale.
- **Zoom e spostamento** del foglio (pinch, rotellina, pulsanti): spazio per tutta la casa.
- **🏠 Stanze**: definisci i locali (da lista o disegnandoli) con livello CEI 64‑8 e carichi
  dedicati, ottieni la **predisposizione per stanza** e la **generazione automatica** dello
  schema (scatole e tubi) da rifinire a mano.

## Uso

Apri `index.html` in un browser, oppure visita il sito pubblicato. I dati sono salvati
localmente nel browser (`localStorage`, chiave `impianto-fili-v1`): nessun server.

## Aggiornamenti

Ad ogni modifica di `index.html`, incrementa la versione nel service worker
(`schema-fili-v1` → `v2` …) così i dispositivi scaricano la nuova versione.
