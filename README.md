# KebApp — Backend

API REST Node.js/Express pour l'application mobile KebApp, une plateforme de commande de kebab géolocalisée.

## Stack technique

- **Runtime** : Node.js
- **Framework** : Express.js
- **Base de données** : MongoDB (Mongoose)
- **Auth** : JWT, bcrypt, Google OAuth 2.0
- **Email** : Resend (réinitialisation de mot de passe)
- **Stockage images** : Cloudinary
- **Déploiement** : Vercel

## Pré-requis

- Node.js >= 18
- Un compte MongoDB Atlas (ou instance MongoDB locale)
- Un compte Cloudinary
- Une clé API Resend
- Un Client ID Google OAuth

## Installation

```bash
git clone https://github.com/NathanDit1/KebApp-Backend.git
cd KebApp-Backend
npm install
```

## Configuration

Crée un fichier `.env` à la racine :

```env
MONGODB_URI=mongodb+srv://...
JWT_SECRET=ton_secret_jwt
CLOUDINARY_CLOUD_NAME=...
CLOUDINARY_API_KEY=...
CLOUDINARY_API_SECRET=...
RESEND_API_KEY=...
GOOGLE_CLIENT_ID=...
```

## Lancement

```bash
npm start
```

Le serveur démarre sur `http://localhost:3000`.

---

## Routes API

### Utilisateurs — `/users`

| Méthode | Route | Description | Auth |
|--------|-------|-------------|------|
| POST | `/users/signup` | Inscription (email + mot de passe) | Non |
| POST | `/users/signin` | Connexion | Non |
| POST | `/users/google` | Connexion via Google OAuth | Non |
| POST | `/users/forgot-password` | Envoi email de réinitialisation | Non |
| POST | `/users/reset-password` | Réinitialisation du mot de passe | Non |
| PUT | `/users/update` | Mise à jour du profil | Oui |
| PUT | `/users/avatar` | Upload avatar (Cloudinary) | Oui |
| GET | `/users/me` | Récupérer les infos de l'utilisateur connecté | Oui |

### Restaurants — `/restaurants`

| Méthode | Route | Description | Auth |
|--------|-------|-------------|------|
| GET | `/restaurants` | Liste des restaurants (search, tags, géoloc) | Non |
| GET | `/restaurants/recommendations` | Recommandations par tags et géoloc | Non |
| GET | `/restaurants/:id` | Détail d'un restaurant | Non |

**Paramètres de requête disponibles :**
- `search` — recherche par nom
- `tags` — filtrer par tags (ex: `poulet,agneau`)
- `latitude` + `longitude` — tri par distance
- `limit` — nombre de résultats

### Commandes — `/commandes`

| Méthode | Route | Description | Auth |
|--------|-------|-------------|------|
| GET | `/commandes` | Historique des commandes de l'utilisateur | Oui |
| POST | `/commandes` | Créer une nouvelle commande | Oui |
| PUT | `/commandes/:id` | Mettre à jour le statut d'une commande | Oui |

**Statuts de commande :** `ACCEPTED` → `PREPARING` → `READY` → `DELIVERED`

---

## Modèles de données

### User
- Authentification locale, Google ou Apple
- Avatar, préférences alimentaires, points de fidélité
- Gestion de mot de passe oublié via token temporaire

### Restaurant
- Infos générales (nom, adresse, téléphone, photos)
- Géolocalisation GeoJSON (pour les requêtes de proximité)
- Menu complet (catégories, prix, sauces, suppléments)
- Tags, note, niveau de prix

### Commande
- Numéro de commande unique (`CMD` + date + 4 chiffres)
- Items commandés avec prix unitaire et quantité
- Statut de livraison + heure estimée d'arrivée

---

## Structure du projet

```
KebApp-Backend/
├── app.js              # Entrée Express
├── bin/www             # Démarrage du serveur
├── models/             # Schémas Mongoose
│   ├── user.js
│   ├── restaurants.js
│   └── commande.js
├── routes/             # Contrôleurs / routes
│   ├── users.js
│   ├── restaurants.js
│   ├── restaurantDetail.js
│   └── commandes.js
├── modules/            # Middlewares
│   ├── checkBody.js    # Validation des champs requis
│   └── checkToken.js   # Vérification JWT
└── vercel.json         # Config déploiement Vercel
```

## Déploiement sur Vercel

Le projet est configuré pour être déployé sur Vercel via `vercel.json`. Assure-toi d'ajouter toutes les variables d'environnement dans les paramètres du projet Vercel.
