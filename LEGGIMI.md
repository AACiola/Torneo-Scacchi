# TorneoScacchi — versione PWA (installabile su Android e iPhone)

## Perché non basta aprire il file come prima

I service worker (il meccanismo che rende l'app installabile e utilizzabile
offline) funzionano solo se i file sono serviti tramite **HTTPS** (o
`localhost`). Aprendo il file direttamente con doppio click (`file://`) il
telefono non mostrerà l'opzione "Installa app": va quindi caricato su un
piccolo spazio web gratuito.

## Come mettere online questa cartella (gratis, 2 minuti)

Scegline una:

**Netlify Drop** (la più semplice, nessun account richiesto)
1. Vai su https://app.netlify.com/drop
2. Trascina l'intera cartella `pwa-app` nella pagina
3. Ti dà subito un link tipo `https://nome-a-caso.netlify.app`

**GitHub Pages** (se hai già un account GitHub)
1. Crea un repository, carica il contenuto di questa cartella
2. Impostazioni → Pages → attiva su branch `main`
3. Il link sarà `https://tuonome.github.io/repo/`

**Cloudflare Pages** — stessa procedura di Netlify, drag&drop su https://pages.cloudflare.com

## Come installarla sul telefono

**Android (Chrome)**
1. Apri il link sul telefono
2. Menu (⋮) → "Installa app" o "Aggiungi a schermata Home"
3. Compare l'icona di TorneoScacchi, si apre a schermo intero come un'app nativa

**iPhone/iPad (Safari — deve essere Safari, non Chrome)**
1. Apri il link in Safari
2. Tocca l'icona di condivisione (quadrato con freccia in su)
3. "Aggiungi a Home"
4. Compare l'icona sulla schermata Home, si apre senza barra degli indirizzi

## Dopo l'installazione

- Funziona completamente offline (i file sono in cache sul dispositivo)
- I dati del torneo restano salvati in locale sul telefono (come nel browser)
- Ogni dispositivo ha i propri dati salvati separatamente: se generi un
  torneo su Android e vuoi vederlo su iPhone, dovrai usare Esporta/Importa
  CSV dall'app come faresti tra due PC diversi
- Per aggiornare l'app in futuro: ricarica semplicemente i file nuovi nello
  stesso spazio di hosting, il service worker aggiorna la cache in automatico
  al riavvio dell'app (potrebbe richiedere di chiuderla e riaprirla una volta)
