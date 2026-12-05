# 🌍 BaMa Travel - AI-Powered African Travel Planner

> Planifiez vos voyages en Afrique de manière intelligente, budgétée et personnalisée.

## 📋 Table des matières

- [À propos](#à-propos)
- [Fonctionnalités](#fonctionnalités)
- [Technologies](#technologies)
- [Installation](#installation)
- [Configuration](#configuration)
- [Démarrage](#démarrage)
- [API Documentation](#api-documentation)
- [Structure du projet](#structure-du-projet)
- [Feuille de route](#feuille-de-route)
- [Contribution](#contribution)

---

## 🎯 À propos

**BaMa Travel** est une plateforme web intelligente qui aide les voyageurs à planifier leurs adventures en Afrique. Utilisant l'IA (Claude API), elle génère des itinéraires personnalisés adaptés au budget, à la durée et au style de voyage de chaque utilisateur.

### Vision
- ✅ Rendre les voyages africains accessibles et abordables
- ✅ Fournir des conseils pratiques et fiables
- ✅ Adapter les suggestions au budget réel
- ✅ Créer une expérience utilisateur simple et élégante

---

## ✨ Fonctionnalités (MVP)

### Phase 1 : Core Features (Semaine 1-2)
- [x] Formulaire de saisie (destination, budget, durée)
- [x] Génération d'itinéraire jour par jour avec IA
- [x] Affichage lisible et élégant de l'itinéraire
- [x] Estimation du coût total par jour
- [x] Chat avec assistant IA pour questions

### Phase 2 : Améliorations (Semaine 3-4)
- [ ] Sauvegarde des voyages (localStorage/DB)
- [ ] Création de comptes utilisateurs
- [ ] Historique des recherches
- [ ] Partage d'itinéraires

### Phase 3 : Avancé (Month 2+)
- [ ] Intégration recherche vols/hôtels
- [ ] Recommandations basées sur ml
- [ ] Booking en ligne
- [ ] Communauté de voyageurs

---

## 🛠️ Technologies

### Frontend
- **HTML5** / **CSS3** ou **React.js**
- **Responsive Design** (Mobile-First)
- Branding élégant inspiré de "Adventurous Africa"

### Backend
- **Node.js** + **Express.js**
- **Claude API** (Anthropic) pour IA
- **CORS** pour communication frontend-backend

### Déploiement
- **Frontend**: Vercel (gratuit, optimisé React)
- **Backend**: Render/Railway (gratuit, Node-friendly)
- **Database**: Firebase/MongoDB Atlas (optionnel)

---

## 🚀 Installation

### Prérequis
- **Node.js** 16+ ([télécharger](https://nodejs.org/))
- **npm** ou **yarn**
- **Clé API Claude** (gratuit, [obtenir ici](https://console.anthropic.com/))
- **Git** (optionnel)

### Étape 1 : Cloner le projet

```bash
git clone https://github.com/votre-username/bama-travel.git
cd bama-travel
```

### Étape 2 : Installer les dépendances

```bash
# Backend
npm install

# Frontend (si React)
cd frontend
npm install
cd ..
```

### Étape 3 : Configuration

Copier `.env.example` en `.env` et remplir vos clés :

```bash
cp .env.example .env
```

Éditer `.env` :
```
CLAUDE_API_KEY=sk-ant-xxx...your-key...
PORT=5000
NODE_ENV=development
```

**Obtenir votre clé Claude :**
1. Aller sur [console.anthropic.com](https://console.anthropic.com/)
2. Créer un compte (gratuit)
3. Générer une clé API
4. Copier-coller dans `.env`

---

## 🎮 Démarrage

### Mode Développement

```bash
# Terminal 1 : Lancer le backend
npm run dev

# Terminal 2 : Lancer le frontend (si React)
cd frontend
npm start
```

Le serveur démarre sur `http://localhost:5000`
L'app démarre sur `http://localhost:3000`

### Mode Production

```bash
npm start
```

---

## 📡 API Documentation

### Base URL
```
http://localhost:5000/api
```

### Endpoints

#### 1️⃣ `POST /generate`
**Générer un itinéraire**

**Request:**
```json
{
  "destination": "Dakar",
  "budget": 500,
  "duration": 5,
  "style": "aventure"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "destination": "Dakar, Sénégal",
    "itinerary": [
      {
        "day": 1,
        "title": "Arrivée & Découverte",
        "activities": ["Musée IFAN", "Corniche"],
        "estimatedCost": 45,
        "tips": "Prendre taxi agréé..."
      }
    ],
    "totalEstimatedCost": 245,
    "budgetStatus": "Parfait"
  }
}
```

#### 2️⃣ `POST /chat`
**Chat avec l'assistant**

**Request:**
```json
{
  "message": "Où loger pas cher ?",
  "destination": "Marrakech"
}
```

**Response:**
```json
{
  "success": true,
  "response": "À Marrakech, les meilleurs quartiers abordables sont Medina et Mellah où vous trouverez des riads de 20-40€/nuit..."
}
```

#### 3️⃣ `POST /estimate-cost`
**Estimer les coûts**

**Request:**
```json
{
  "destination": "Zanzibar",
  "duration": 5,
  "style": "plage"
}
```

**Response:**
```json
{
  "success": true,
  "costBreakdown": {
    "accommodation": 35,
    "meals": 15,
    "activities": 30,
    "transport": 10,
    "other": 10
  },
  "costPerDay": 100,
  "totalEstimate": 500
}
```

#### 4️⃣ `GET /health`
**Vérifier le statut**

**Response:**
```json
{
  "status": "ok",
  "service": "BaMa Travel API",
  "timestamp": "2025-01-15T10:30:00Z"
}
```

---

## 📁 Structure du Projet

```
bama-travel/
│
├── server.js                    # Point d'entrée backend
├── apiService.js               # Service API client
├── package.json                # Dépendances Node
├── .env.example               # Template variables env
├── .env                       # Variables env (SECRET - .gitignore)
├── README.md                  # Cette documentation
│
├── frontend/                  # (Optionnel - si React)
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── FormVoyage.jsx
│   │   │   ├── Itinerary.jsx
│   │   │   └── ChatAssistant.jsx
│   │   ├── pages/
│   │   │   └── HomePage.jsx
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── App.jsx
│   │   └── index.js
│   └── package.json
│
├── bama-travel-demo.html      # Démo HTML standalone
│
├── docs/                       # Documentation
│   ├── ARCHITECTURE.md
│   ├── DEPLOYMENT.md
│   └── CONTRIBUTING.md
│
└── .gitignore
```

---

## 🌐 Déploiement

### Frontend (Vercel)

```bash
# 1. Installer Vercel CLI
npm i -g vercel

# 2. Déployer
vercel

# 3. Suivre les instructions
```

**Lien rapide**: [Vercel Dashboard](https://vercel.com)

### Backend (Render)

1. Push code sur GitHub
2. Aller sur [render.com](https://render.com)
3. Créer "New Web Service"
4. Connecter GitHub repo
5. Définir:
   - **Build Command**: `npm install`
   - **Start Command**: `node server.js`
6. Ajouter variables d'env dans Render Dashboard
7. Deploy!

---

## 📈 Feuille de Route

### ✅ MVP (Janvier 2025)
- Formulaire + Itinéraire + Chat basique
- Déploiement en ligne
- 50+ destinations supportées

### 📅 Q1 2025
- Auth utilisateurs
- Sauvegarde itinéraires
- Dashboard personnel

### 📅 Q2 2025
- Intégration Booking.com / Skyscanner
- Recommandations ML
- Multilangue

### 📅 Q3 2025
- Mobile app (React Native)
- Communauté & forums
- Partenaires locaux

---

## 🤝 Contribution

Les contributions sont les bienvenues! Pour démarrer :

1. Fork le repo
2. Créer une branche (`git checkout -b feature/awesome-feature`)
3. Commit changements (`git commit -am 'Add awesome feature'`)
4. Push vers la branche (`git push origin feature/awesome-feature`)
5. Ouvrir une Pull Request

### Guidelines
- Code: JavaScript (ES6+)
- Style: Prettier + ESLint
- Tests: Jest (quand possible)
- Docs: Update README pour features nouvelles

---

## ❓ FAQ

### Q: Comment ajouter une nouvelle destination ?
**R**: Les destinations sont générées dynamiquement par Claude IA. Aucune base de données requise! Juste taper la destination dans le formulaire.

### Q: Où stocker les itinéraires sauvegardés ?
**R**: Pour MVP: localStorage (navigateur). Pour production: Firebase ou MongoDB.

### Q: Coûts de fonctionnement ?
**R**: 
- Frontend: Vercel = Gratuit
- Backend: Render = Gratuit (tier hobby)
- Claude API: $0.003/1K input tokens, $0.015/1K output tokens

### Q: Peut-on utiliser un autre modèle IA ?
**R**: Oui! Remplacer client Anthropic par OpenAI, Mistral, etc. Code modulaire.

---

## 📝 License

MIT License - voir [LICENSE](LICENSE) file

---

## 📞 Contact & Support

- **Email**: contact@bamatravel.com
- **Discord**: [Rejoindre le serveur](https://discord.gg/bamatravel)
- **Twitter**: [@BaMaTravel](https://twitter.com/bamatravel)
- **Issues**: [GitHub Issues](https://github.com/votre-username/bama-travel/issues)

---

## 🎉 Merci!

Merci d'utiliser BaMa Travel! Si vous aimez le projet, n'hésitez pas à⭐ sur GitHub et partager avec vos amis.

**Happy travels! 🌍✈️**

---

**Dernière mise à jour**: Janvier 2025  
**Version**: 1.0.0 (MVP)
