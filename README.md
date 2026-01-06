# 🛍️ Gestion des Produits App

Application web complète de gestion des produits avec interface d'administration et client, développée avec **React** (frontend) et **Node.js** (backend).

## 📋 Description

Cette application permet de gérer un catalogue de produits avec les fonctionnalités suivantes :
- 👤 **Authentification utilisateur** (admin/client)
- 📦 **Gestion des produits** (CRUD complet)
- 🏷️ **Gestion des catégories**
- 📱 **Interface responsive**
- 🔐 **Contrôle d'accès par rôles**

## 🏗️ Architecture

```
📁 gestion-produits-app/
├── 📁 backend/           # API REST Node.js
│   ├── 📁 controllers_server/
│   ├── 📁 models/
│   ├── 📁 routes_server/
│   ├── 📁 services/
│   ├── 📁 middelwares/
│   └── 📄 server.js
└── 📁 frontend/          # Interface React
    ├── 📁 src/
    │   ├── 📁 compenents/
    │   │   ├── 📁 admin/
    │   │   └── 📁 client/
    │   └── 📁 sevices/
    └── 📁 public/
```

## 🚀 Technologies utilisées

### Backend
- **Node.js** - Runtime JavaScript
- **Express.js** - Framework web
- **MongoDB/MySQL** - Base de données
- **JWT** - Authentification
- **Multer** - Upload de fichiers

### Frontend
- **React** - Interface utilisateur
- **CSS3** - Stylisation
- **Axios** - Client HTTP

## 📦 Installation

### Prérequis
- **Node.js** (v14 ou supérieur)
- **npm** ou **yarn**
- **MongoDB** ou **MySQL**

### 1. Cloner le repository
```bash
git clone https://github.com/ines-gharbi/gestion-produits-app.git
cd gestion-produits-app
```

### 2. Installation du Backend
```bash
cd backend
npm install
npm start
```
Le serveur sera accessible sur `http://localhost:5000`

### 3. Installation du Frontend
```bash
cd frontend
npm install
npm start
```
L'application sera accessible sur `http://localhost:3000`

## ⚙️ Configuration

### Variables d'environnement (Backend)
Créez un fichier `.env` dans le dossier `backend/` :
```env
PORT=5000
DB_CONNECTION_STRING=mongodb://localhost:27017/gestion-produits
JWT_SECRET=votre_secret_jwt
```

## 🎯 Fonctionnalités

### Interface Admin
- ✅ Connexion sécurisée
- ✅ Gestion des produits (Ajouter, Modifier, Supprimer)
- ✅ Gestion des catégories
- ✅ Upload d'images produits
- ✅ Dashboard administrateur

### Interface Client
- ✅ Consultation du catalogue
- ✅ Recherche de produits
- ✅ Filtrage par catégories
- ✅ Affichage détaillé des produits

## 📱 Captures d'écran

*// À ajouter : captures d'écran de l'interface*

## 🔧 API Endpoints

### Authentification
- `POST /api/login` - Connexion utilisateur
- `GET /api/profile` - Profil utilisateur

### Produits
- `GET /api/products` - Liste des produits
- `POST /api/products` - Créer un produit
- `PUT /api/products/:id` - Modifier un produit
- `DELETE /api/products/:id` - Supprimer un produit

### Catégories
- `GET /api/categories` - Liste des catégories
- `POST /api/categories` - Créer une catégorie
- `PUT /api/categories/:id` - Modifier une catégorie
- `DELETE /api/categories/:id` - Supprimer une catégorie

## 👥 Contribution

1. Fork le projet
2. Créez votre branche de feature (`git checkout -b feature/AmazingFeature`)
3. Commitez vos changements (`git commit -m 'Add some AmazingFeature'`)
4. Pushez vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrez une Pull Request

## 📝 Licence

Ce projet est sous licence MIT. Voir le fichier `LICENSE` pour plus de détails.

## 👩‍💻 Auteur

**Ines Gharbi**
- GitHub: [@ines-gharbi](https://github.com/ines-gharbi)

## 🤝 Support

Si vous avez des questions ou des suggestions, n'hésitez pas à :
- Ouvrir une [issue](https://github.com/ines-gharbi/gestion-produits-app/issues)
- Me contacter directement

---

⭐ **N'hésitez pas à mettre une étoile si ce projet vous a aidé !**