# ⏳ TimeTravel Agency — Webapp Interactive

Webapp moderne et immersive pour une agence de voyage **temporel de luxe** (fictive), créée avec l'aide de l'IA générative. Trois destinations d'exception, un chatbot conseiller, un quiz de recommandation personnalisée et un formulaire de réservation.

🔗 **Démo en ligne :** _(ajoutez ici l'URL Vercel une fois déployée)_

---

## 🛠️ Stack technique

- **HTML5 / CSS3 / JavaScript** (vanilla) — site **statique**, aucun build nécessaire
- **Google Fonts** : Cormorant Garamond (titres) + Inter (corps)
- **Chatbot** : moteur conversationnel à base de règles (fonctionne sans backend). Voir la variante API Mistral plus bas.
- **Design** : dark mode premium, accents or, responsive mobile-first
- **Hébergement** : Vercel / Netlify / GitHub Pages

## ✨ Features

- Hero plein écran animé (titre en apparition, zoom lent de fond)
- Galerie de **3 destinations** en cards interactives + fiches détaillées (modal)
- **Chatbot « Chronos »** : conseille sur les destinations, prix, sécurité et FAQ
- **Quiz de recommandation** (4 questions → destination idéale + explication)
- Formulaire de **réservation** avec validation
- **FAQ** en accordéon
- Animations subtiles au scroll, micro-interactions, navigation mobile (hamburger)

## 🗺️ Destinations

| Époque | Thème | Durée | Prix / pers. |
|---|---|---|---|
| Paris 1889 | Belle Époque, Tour Eiffel | 5 j / 4 n | 12 500 € |
| Crétacé -65M | Dinosaures, nature préhistorique | 3 j / 2 n | 24 900 € |
| Florence 1504 | Renaissance, art, Michel-Ange | 4 j / 3 n | 15 900 € |

## 🤖 IA utilisées (transparence)

- **Maquette & base de l'app** : prompt vibe coding (voir `PROMPT_BASE44.md`)
- **Chatbot** : moteur de règles JS (option API Mistral `mistral-small`)
- **Visuels** : images générées lors du 1er projet TimeTravel Agency (dossier `assets/`)

## 📁 Structure

```
timetravel-agency/
├── index.html          # toute l'app (HTML + CSS + JS)
├── assets/             # images des 3 destinations
│   ├── paris-1..4.png
│   ├── cretace-1..4.png
│   └── florence-1..4.png
└── README.md
```

## ▶️ Lancer en local

Aucune installation. Double-cliquez sur `index.html`, **ou** servez le dossier :

```bash
# avec Python
python3 -m http.server 8000
# puis ouvrez http://localhost:8000
```

## 🚀 Déploiement

### Option A — Vercel (recommandé)
1. Poussez ce dossier sur un dépôt GitHub.
2. Sur [vercel.com](https://vercel.com) → **Add New Project** → importez le dépôt.
3. Framework Preset : **Other** (site statique, pas de build). Cliquez **Deploy**.
4. Vercel fournit une URL publique instantanée.

### Option B — GitHub
```bash
git init
git add .
git commit -m "TimeTravel Agency — webapp interactive"
git branch -M main
git remote add origin https://github.com/<votre-compte>/timetravel-agency.git
git push -u origin main
```

### Option C — Netlify / GitHub Pages
Drag & drop du dossier sur Netlify, ou activez GitHub Pages sur la branche `main` (racine).

## 🔌 Brancher l'API Mistral (optionnel)

Le chatbot fonctionne hors-ligne via des règles. Pour un vrai LLM, créez une fonction serverless (ex. `/api/chat` sur Vercel) qui appelle `https://api.mistral.ai/v1/chat/completions` avec le *system prompt* de Chronos, puis remplacez `botReply()` par un `fetch` vers cette route. **Ne jamais exposer la clé API côté client.**

## 📄 Licence

Projet pédagogique — M1/M2 Digital & IA. Univers, destinations et tarifs **fictifs**.
