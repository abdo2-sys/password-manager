# 🔐 CryptoVault — Gestionnaire de mots de passe sécurisé

Projet fullstack : **Backend Flask (Python)** + **Frontend React (Vite)**

## Architecture

```
password-manager/
├── backend/
│   ├── app.py              # API Flask
│   ├── requirements.txt    # Dépendances Python
│   └── vault.json          # Coffre chiffré (généré automatiquement)
└── frontend/
    ├── index.html
    ├── package.json
    ├── vite.config.js
    └── src/
        ├── App.jsx           # Composant principal
        ├── App.css           # Styles globaux
        ├── main.jsx          # Point d'entrée React
        ├── context/
        │   └── AuthContext.jsx   # Contexte d'authentification
        ├── utils/
        │   └── api.js            # Fonctions API
        ├── pages/
        │   ├── AuthPage.jsx      # Login / Register
        │   ├── VaultPage.jsx     # Liste des mots de passe
        │   └── GeneratorPage.jsx # Générateur + complexité
        └── components/
            └── Sidebar.jsx       # Navigation latérale
```

## Concepts de sécurité implémentés

| Concept | Usage |
|---------|-------|
| **SHA-256** | Hachage du mot de passe maître (non réversible) |
| **AES-256-CBC** | Chiffrement symétrique des mots de passe stockés |
| **Dérivation de clé** | La clé AES est dérivée du mot de passe maître via SHA-256 |
| **IV aléatoire** | Vecteur d'initialisation unique pour chaque chiffrement |
| **PKCS7 Padding** | Padding standard pour AES en mode bloc |
| **Génération sécurisée** | `secrets` Python pour les mots de passe forts |

## Lancement

### 1. Backend (Flask)

```bash
cd backend
pip install -r requirements.txt
python app.py
# → http://localhost:8000
```

### 1.1 Initialiser la base de données

```bash
cd backend
python -m database.init_db
```

### 2. Frontend (React)

```bash
cd frontend
npm install
npm run dev
# → check terminal (Vite default port may vary, commonly 5173)
```

## Endpoints API

| Méthode | Route | Description |
|---------|-------|-------------|
| GET  | `/api/status` | Vérifie si un compte existe |
| POST | `/api/register` | Crée le mot de passe maître |
| POST | `/api/login` | Vérifie le mot de passe maître |
| POST | `/api/passwords` | Liste les mots de passe (déchiffrés) |
| POST | `/api/passwords/add` | Ajoute un mot de passe (chiffré) |
| POST | `/api/passwords/delete` | Supprime une entrée |
| POST | `/api/generate` | Génère un mot de passe fort |
| POST | `/api/complexity` | Analyse la complexité |

## Analyse de complexité (Partie 4)

L'endpoint `/api/complexity` calcule :
- **Taille de l'alphabet** selon les types de caractères utilisés
- **Nombre de combinaisons** = alphabet^longueur
- **Temps de brute-force** estimé à 10¹² tentatives/seconde (GPU)
- **Temps de hachage SHA-256** mesuré en ms
- **Niveau de force** : Très faible / Faible / Moyen / Fort / Très fort
