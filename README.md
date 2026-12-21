# GTA 6 Hub — Compagnon Leonida

Application personnelle en français dédiée à **Grand Theft Auto VI**.

Design aux couleurs officielles GTA 6 (dégradé sunset violet → rose → orange).  
PWA installable sur Android.

## Sections

- **Accueil** — Vue d’ensemble + dernières actualités
- **Actualités** — Infos officielles et communauté (prête pour flux 𝕏)
- **Codes de triche** — PS5 & Xbox Series
- **Wiki** — Personnages & régions de Leonida
- **Guides** — Structure prête à enrichir

## Lancer l’app

```bash
cd gta6-hub
npm install
npm run dev
```

Ouvre ensuite **http://localhost:3000** dans ton navigateur.

### Installer sur Android (PWA)

1. Ouvre l’app dans Chrome sur ton téléphone
2. Menu → « Ajouter à l’écran d’accueil » / « Installer l’application »
3. L’icône apparaît comme une vraie app

## Mettre à jour le contenu

Les données sont dans des fichiers JSON simples :

| Fichier | Contenu |
|---------|---------|
| `src/data/news.json` | Actualités |
| `src/data/cheats.json` | Codes de triche |
| `src/data/wiki.json` | Personnages & régions |

Tu peux les modifier librement. Pour un flux automatique depuis 𝕏, on pourra ajouter ensuite une route API ou un script de mise à jour.

## Technologies

- Next.js 16 + React 19
- Tailwind CSS 4
- TypeScript
- PWA (manifest + icons)

## Disclaimer

Application fan non officielle.  
Non affiliée à Rockstar Games ou Take-Two Interactive.
