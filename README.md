# Historia Chronos

Piattaforma web statica di storia universale pubblicata su **Cloudflare Pages** (`https://historia-chronos.pages.dev`).

## Struttura del progetto

```text
historia-chronos/
├── index.html                 # Entry point leggero (~66 KB) con header, hero, Programma e contenitori view
├── script.js                  # Controller unico navigazione, lazy loading Mega Aree, quiz, glossario e Chronos AI
├── style.css                  # Stili globali, footer, modali e layout responsive
├── atlante.js                 # Logica Atlante & Monete con lazy loading di dati e D3/TopoJSON
├── atlante.css                # Stili dell'Atlante isolati sotto #viewAtlante
├── mappe-storiche.html        # Pagina standalone Mappe Storiche & Timeline
├── mappe-storiche.js          # Motore D3/TopoJSON delle tappe storiche
├── data/
│   ├── nazioni.json           # Dataset di 195 nazioni (caricato su richiesta)
│   └── mega-aree/             # Frammenti HTML delle 5 Mega Aree (caricati su richiesta)
│       ├── economia.html
│       ├── guerre.html
│       ├── potere.html
│       ├── cultura.html
│       └── crisi.html
├── lezioni/                   # 58 pagine HTML statiche (lez-1-1 .. lez-4-11)
├── sitemap.xml & robots.txt   # Configurazione SEO (60 URL indicizzati)
├── _headers                   # Intestazioni Cloudflare Pages (esclusione indicizzazione _archivio/)
└── _archivio/                 # Copia di sicurezza di file legacy e vecchi workflow (non in uso)
```

## Funzionalità principali

- **Programma Scolastico:** 58 lezioni suddivise in Età Antica, Medievale, Moderna e Contemporanea, con audio Spotify, sintesi e quiz interattivi.
- **Mega Aree Tematiche:** 5 filoni trasversali caricati in lazy loading (`fetch`) solo all'apertura dell'area scelta.
- **Atlante & Monete:** planisfero zoomabile, mappamondo 3D rotabile, schede di 195 nazioni e mappa interattiva delle valute (D3.js + TopoJSON caricati dinamicamente).
- **Mappe Storiche & Timeline:** atlante diacronico animato dal 3000 a.C. al Novecento collegato alle lezioni.
- **Chronos AI Tutor:** assistente didattico collegato al Cloudflare Worker (`CHRONOS_AI_WORKER_URL` in `script.js`).

## Sviluppo locale e deploy

Poiché le Mega Aree e `data/nazioni.json` vengono caricati tramite `fetch()`, in locale avvia un server HTTP statico dalla root del progetto:

```bash
python3 -m http.server 8000
```

Poi apri `http://localhost:8000`.

Per il deploy su **Cloudflare Pages** non serve alcun comando di build: pubblica direttamente la root del repository (`Build output directory: /`).

## Aggiungere una nuova lezione

1. Crea il file `lezioni/lez-X-Y.html` partendo da una lezione esistente.
2. Aggiungi la card corrispondente in `index.html` dentro `#viewProgramma`.
3. Aggiungi l'URL della nuova lezione in `sitemap.xml`.
