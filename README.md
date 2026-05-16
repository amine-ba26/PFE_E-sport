# PFE E-sport: Plateforme E-commerce

## Description du Projet

Ce projet est une plateforme e-commerce complète, conçue pour la vente de produits liés à l'e-sport. Il intègre des fonctionnalités avancées pour la gestion des produits, des commandes, des utilisateurs, ainsi que des outils d'analyse et de prédiction pour les vendeurs et les administrateurs. La plateforme supporte plusieurs rôles d'utilisateurs (clients, vendeurs, administrateurs, super administrateurs) avec des interfaces dédiées pour chacun.

## Fonctionnalités

La plateforme offre un large éventail de fonctionnalités, incluant :

*   **Gestion des Utilisateurs et Authentification :** Inscription, connexion, gestion des profils, rôles basés sur les permissions (client, vendeur, admin, super admin).
*   **Catalogue de Produits :** Affichage des produits par catégorie, recherche, détails des produits, gestion des stocks.
*   **Panier d'Achat et Commandes :** Ajout au panier, processus de commande, suivi des commandes.
*   **Système de Paiement :** Intégration de Stripe pour des transactions sécurisées.
*   **Messagerie Instantanée :** Chat en temps réel entre utilisateurs, vendeurs et administrateurs via WebSockets.
*   **Notifications :** Système de notification pour les mises à jour de commandes, messages, etc.
*   **Tableaux de Bord (Dashboards) :**
    *   **Client :** Historique des commandes, liste de souhaits.
    *   **Vendeur :** Gestion des produits, suivi des ventes, statistiques, prédictions de ventes, gestion des commissions.
    *   **Administrateur :** Gestion des utilisateurs, des produits, des catégories, des promotions, des applications vendeurs.
    *   **Super Administrateur :** Vue d'ensemble et contrôle total de la plateforme.
*   **Analyse et Prédiction :** Outils d'analyse de données et de prédiction de ventes pour les vendeurs et administrateurs.
*   **Promotions et Affiliation :** Gestion des promotions et programme d'affiliation.
*   **Portail B2B :** Interface dédiée aux partenariats commerciaux.
*   **Forum :** Espace de discussion pour la communauté.
*   **Politiques :** Pages dédiées aux politiques de confidentialité, de retour et conditions générales.

## Technologies Utilisées

Le projet est construit avec une architecture moderne, utilisant les technologies suivantes :

### Frontend

*   **React.js :** Bibliothèque JavaScript pour la construction d'interfaces utilisateur interactives.
*   **TypeScript :** Sur-ensemble de JavaScript qui ajoute le typage statique.
*   **Vite :** Outil de build rapide pour les projets web.
*   **Tailwind CSS :** Framework CSS utilitaire pour un stylisme rapide et réactif.
*   **React Router DOM :** Pour la gestion de la navigation et des routes de l'application.
*   **Zustand :** Bibliothèque de gestion d'état légère et rapide.
*   **Axios :** Client HTTP pour effectuer des requêtes API.

### Backend

*   **FastAPI :** Framework web Python moderne et rapide pour la construction d'APIs.
*   **Python :** Langage de programmation principal pour le backend.
*   **Pymongo / Motor :** Pilotes MongoDB pour la communication avec la base de données.
*   **JWT (JSON Web Tokens) :** Pour l'authentification sécurisée des utilisateurs.
*   **WebSockets :** Pour la communication en temps réel (chat).
*   **Scikit-learn, Pandas, NumPy :** Bibliothèques pour l'analyse de données et les modèles de prédiction.
*   **Stripe :** Intégration pour le traitement des paiements.
*   **Celery & Redis :** Pour la gestion des tâches asynchrones et la mise en cache.
*   **Boto3 :** SDK AWS pour l'intégration avec des services comme S3 (pour le stockage d'images).

### Base de Données

*   **MongoDB :** Base de données NoSQL orientée document.

### Déploiement

*   **Docker :** Plateforme pour développer, expédier et exécuter des applications dans des conteneurs.
*   **Docker Compose :** Outil pour définir et exécuter des applications Docker multi-conteneurs.

## Prérequis

Avant de commencer, assurez-vous d'avoir installé les éléments suivants :

*   [Docker](https://docs.docker.com/get-docker/)
*   [Docker Compose](https://docs.docker.com/compose/install/)

## Installation

Suivez ces étapes pour configurer et exécuter le projet localement.

### 1. Clonage du dépôt

```bash
git clone https://github.com/neyfour/PFE_E-sport.git
```

### 2. Configuration des variables d'environnement

Créez un fichier `.env` à la racine du dossier `backend` et un autre à la racine du dossier `frontend` (si nécessaire, pour VITE_API_URL).

**Exemple pour `backend/.env` :**

```
MONGO_URI=mongodb+srv://votre_utilisateur:votre_motdepasse@votre_cluster.mongodb.net/ecommerce_db?retryWrites=true&w=majority
JWT_SECRET=votre_secret_jwt_tres_long_et_securise
STATIC_DIR=/app/static
CORS_ORIGINS=http://localhost:3000,http://localhost:5173
STRIPE_SECRET_KEY=sk_test_votre_cle_secrete_stripe
STRIPE_PUBLIC_KEY=pk_test_votre_cle_publique_stripe
EMAIL_HOST_USER=votre_email@example.com
EMAIL_HOST_PASSWORD=votre_mot_de_passe_email
AWS_ACCESS_KEY_ID=votre_cle_acces_aws
AWS_SECRET_ACCESS_KEY=votre_cle_secrete_aws
AWS_REGION=votre_region_aws
AWS_BUCKET_NAME=votre_nom_bucket_s3
```

**Exemple pour `frontend/.env` (à la racine du projet frontend, s'il y a un fichier .env pour vite) :**

```
VITE_API_URL=http://localhost:8000
```

*Assurez-vous de remplacer les valeurs d'exemple par vos propres informations d'identification et clés API.*

### 3. Lancement avec Docker Compose

Depuis la racine du projet (`PFE_E-sport-main`), exécutez la commande suivante :

```bash
docker-compose up --build
```

Cette commande va construire les images Docker pour le frontend et le backend, puis démarrer tous les services (frontend, backend, MongoDB).

## Utilisation

### Accès à l'application

*   **Frontend :** Une fois les services démarrés, l'application frontend sera accessible via votre navigateur à l'adresse `http://localhost:3000`.
*   **Backend API :** L'API backend sera disponible sur `http://localhost:8000`.

### Rôles des Utilisateurs

La plateforme gère différents rôles :

*   **Client :** Peut naviguer, acheter des produits, suivre les commandes, chatter avec les vendeurs.
*   **Vendeur :** Peut gérer ses produits, voir ses ventes, accéder aux statistiques et prédictions, chatter avec les clients et les administrateurs.
*   **Administrateur :** Gère les utilisateurs, les produits, les catégories, les promotions, et supervise les vendeurs.
*   **Super Administrateur :** Accès complet à toutes les fonctionnalités et configurations de la plateforme.

## Structure du Projet

```
PFE_E-sport-main/
├── backend/                  # Code source du backend (FastAPI)
│   ├── Dockerfile            # Dockerfile pour le service backend
│   ├── main.py               # Point d'entrée de l'application FastAPI
│   ├── requirements.txt      # Dépendances Python
│   ├── models/               # Modèles de données MongoDB
│   ├── routers/              # Définitions des routes API
│   ├── static/               # Fichiers statiques (ex: images uploadées)
│   └── ...
├── public/                   # Fichiers statiques du frontend (images, etc.)
├── src/                      # Code source du frontend (React/TypeScript)
│   ├── App.tsx               # Composant racine et routes de l'application
│   ├── api/                  # Services d'API pour le frontend
│   ├── components/           # Composants React réutilisables
│   ├── pages/                # Pages de l'application
│   ├── store/                # Gestion de l'état (Zustand)
│   ├── styles/               # Fichiers CSS/Tailwind
│   └── ...
├── docker-compose.yml        # Configuration Docker Compose
├── Dockerfile.frontend       # Dockerfile pour le service frontend
├── package.json              # Dépendances Node.js du frontend
├── README.md                 # Ce fichier
└── ...
```

## Contribuer

Les contributions sont les bienvenues ! Veuillez suivre les étapes suivantes :

1.  Forker le dépôt.
2.  Créer une nouvelle branche (`git checkout -b feature/nouvelle-fonctionnalite`).
3.  Effectuer vos modifications et les commiter (`git commit -m 'Ajout d'une nouvelle fonctionnalité'`).
4.  Pousser la branche (`git push origin feature/nouvelle-fonctionnalite`).
5.  Ouvrir une Pull Request.

## Licence

Ce projet est sous licence MIT. 
