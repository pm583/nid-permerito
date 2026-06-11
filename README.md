# NID — Simulatore Per Merito

Calcolatore interattivo del finanziamento Per Merito per i corsi NID.  
Uso interno — Ufficio Orientamenti.

## Struttura

```
nid-permerito/
├── index.html       # App completa (single-file, logo embedded)
└── README.md        # Questo file
```

## Come funziona

Il simulatore è un'applicazione single-page HTML/CSS/JS senza dipendenze esterne.  
Il logo NID è embedded in base64 direttamente nell'HTML.

### Logica di calcolo

- **Triennali**: finanziamento = retta annuale × 3 anni (cap €20.000)
- **Master**: finanziamento = costo corso (cap €10.000)
- **Tasso**: 2,5% fisso annuo
- **Carenza**: 24 mesi (rimborso inizia dopo 2 anni)
- **Formula**: ammortamento francese (rate costanti)

## Deploy

### Opzione 1 — Static hosting (consigliato)
Qualsiasi hosting statico funziona: Netlify, Vercel, GitHub Pages, ecc.

```bash
# Netlify CLI
netlify deploy --dir . --prod

# Vercel CLI
vercel --prod
```

### Opzione 2 — Server locale (sviluppo)
```bash
# Python
python3 -m http.server 3000

# Node (npx)
npx serve .
```

Poi apri `http://localhost:3000`

### Opzione 3 — File standalone
Apri direttamente `index.html` nel browser. Funziona offline, nessuna installazione.

## Aggiornare i corsi o i prezzi

I dati sono nel blocco `<script>` in fondo all'`index.html`, nella variabile `data`:

```js
const data = {
  triennali: [
    { name: "Moda & Fashion Design", annuale: 4500, anni: 3, cap: 20000 },
    ...
  ],
  master: [
    { name: "Motion Design", annuale: 5600, anni: 1, cap: 10000 },
    ...
  ]
};
```

Per aggiornare un prezzo basta modificare il valore `annuale`.  
Per aggiungere un corso basta aggiungere un oggetto all'array.

## Aggiornare il logo

Il logo è in base64 nell'attributo `src` del tag `<img class="logo-img">`.  
Per sostituirlo, converti il nuovo file PNG in base64 e sostituisci la stringa:

```bash
base64 -i nuovo-logo.png | tr -d '\n'
```

