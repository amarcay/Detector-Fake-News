# 🔍 Détecteur de Fake News

Un système intelligent de détection de fake news utilisant un agent IA avec recherche web, disponible via une extension Chrome pour Bluesky.

## 📋 Description

Ce projet a pour objectif de créer un système de détection de fake news en temps réel. Plutôt que d'utiliser un modèle de machine learning classique, nous avons opté pour une approche basée sur un **agent IA** équipé d'un **outil de recherche web** (DuckDuckGo). Cette solution permet une analyse contextuelle et factuelle des informations en s'appuyant sur des sources vérifiables.

L'agent est accessible via une **extension Chrome** qui s'intègre directement dans l'interface de Bluesky, permettant aux utilisateurs de vérifier instantanément la crédibilité des posts qu'ils consultent.

## 🏗️ Architecture

Le projet se compose de deux parties principales :

### 1. **Serveur Backend (FastAPI)**
- **Modèle LLM** : Llama 3.2 via Ollama
- **Agent React** : Agent LangGraph avec capacité de raisonnement et d'action
- **Outil de recherche** : DuckDuckGo Search pour la vérification factuelle
- **API REST** : Endpoint `/check_fake_news` pour analyser les contenus

### 2. **Extension Chrome**
- **Plateforme cible** : Bluesky (bsky.app)
- **Fonctionnalité** : Bouton "Check Fake News" intégré dans chaque post
- **Interface** : Popup affichant l'analyse détaillée

## 🚀 Technologies Utilisées

- **Backend** :
  - FastAPI (API REST)
  - LangChain & LangGraph (orchestration de l'agent)
  - Ollama (modèle Llama 3.2)
  - DuckDuckGo Search (recherche web)
  - Uvicorn (serveur ASGI)

- **Frontend** :
  - Extension Chrome (Manifest V3)
  - JavaScript vanilla (content script)

- **Infrastructure** :
  - Docker (containerisation)
  - Python 3.11

## 📦 Installation

### Prérequis

- Python 3.10+
- Docker (optionnel, pour l'utilisation en conteneur)
- Ollama installé localement (si utilisation sans Docker)
- Chrome ou navigateur Chromium

### Installation locale

1. **Cloner le dépôt** :
```bash
git clone <url-du-repo>
cd "Detector Fake News"
```

2. **Installer les dépendances** :
```bash
# Avec uv (recommandé)
uv sync

# Ou avec pip
pip install -e .
```

3. **Installer et démarrer Ollama** :
```bash
# Télécharger Ollama depuis https://ollama.com
# Puis télécharger le modèle
ollama pull llama3.2
```

4. **Démarrer le serveur** :
```bash
# Démarrer Ollama en arrière-plan
ollama serve &

# Démarrer le serveur FastAPI
uvicorn server:app --host 0.0.0.0 --port 8000
```

### Installation avec Docker

1. **Construire l'image** :
```bash
docker build -t fake-news-detector .
```

2. **Lancer le conteneur** :
```bash
docker run -p 8000:8000 fake-news-detector
```

Le conteneur démarre automatiquement Ollama, télécharge le modèle Llama 3.2 et lance le serveur FastAPI.

### Installation de l'extension Chrome

1. Ouvrir Chrome et aller dans `chrome://extensions/`
2. Activer le **Mode développeur** (en haut à droite)
3. Cliquer sur **Charger l'extension non empaquetée**
4. Sélectionner le dossier `extension/`
5. L'extension est maintenant installée et active sur Bluesky

## 💻 Utilisation

### Via l'extension Chrome

1. Naviguer vers [bsky.app](https://bsky.app)
2. Sur chaque post, un bouton **"Check Fake News"** apparaît dans le menu déroulant
3. Cliquer sur le bouton pour analyser le contenu du post
4. Une popup affiche l'analyse détaillée avec :
   - **Analyse Initiale du Contenu** : Évaluation de la forme et du ton
   - **Vérification des Faits** : Résultats de la recherche web avec sources
   - **Verdict Final** : Conclusion (VRAI, TROMPEUR/HORS CONTEXTE, FAKE NEWS, NON VÉRIFIABLE)

### Via l'API REST

```bash
curl -X POST "http://localhost:8000/check_fake_news" \
  -H "Content-Type: application/json" \
  -d '{"post_text": "Votre texte à analyser ici"}'
```

Réponse :
```json
{
  "analysis": "**1. Analyse Initiale du Contenu**\n...\n**2. Vérification des Faits**\n...\n**3. Verdict Final & Synthèse**\n..."
}
```

## 🎯 Méthodologie de l'Agent

L'agent suit une méthodologie rigoureuse en trois étapes :

1. **Analyse Initiale** : Évaluation de la forme, du ton, de la plausibilité et identification des "drapeaux rouges"
2. **Vérification des Faits** : Recherche web ciblée avec hiérarchisation des sources (agences de presse, médias spécialisés, sources primaires)
3. **Verdict Final** : Attribution d'un verdict avec justification détaillée

### Types de Verdicts

- **VRAI** : Affirmation factuellement exacte et corroborée
- **TROMPEUR / HORS CONTEXTE** : Contient des éléments de vérité mais présentés de manière trompeuse
- **FAKE NEWS** : Affirmation factuellement incorrecte et démentie
- **NON VÉRIFIABLE** : Aucune source fiable ne permet de confirmer ou d'infirmer

## 🔧 Configuration

### Modifier le modèle LLM

Dans `server.py`, ligne 32 :
```python
llm = ChatOllama(model="llama3.2")  # Changer le modèle ici
```

### Modifier l'URL du serveur dans l'extension

Dans `extension/content.js`, ligne 112 :
```javascript
const response = await fetch("http://127.0.0.1:8000/check_fake_news", {
  // Modifier l'URL si le serveur est sur un autre port/hôte
```

## 📁 Structure du Projet

```
Detector Fake News/
├── server.py              # Serveur FastAPI avec l'agent
├── pyproject.toml         # Dépendances Python
├── Dockerfile             # Configuration Docker
├── entrypoint.sh          # Script de démarrage du conteneur
├── extension/             # Extension Chrome
│   ├── manifest.json      # Configuration de l'extension
│   ├── content.js         # Script d'injection dans Bluesky
│   ├── Styles.css         # Styles CSS
│   └── icons/             # Icônes de l'extension
└── README.md              # Ce fichier
```

## 🐛 Dépannage

### Le serveur ne démarre pas
- Vérifier qu'Ollama est bien installé et en cours d'exécution
- Vérifier que le modèle `llama3.2` est téléchargé : `ollama list`

### L'extension ne fonctionne pas
- Vérifier que le serveur backend est accessible sur `http://127.0.0.1:8000`
- Vérifier la console du navigateur (F12) pour les erreurs
- S'assurer que l'extension est activée dans `chrome://extensions/`

### Erreurs CORS
- Le serveur est configuré pour autoriser toutes les origines en développement
- Pour la production, modifier les paramètres CORS dans `server.py`

## 📝 Notes

- Ce projet est conçu pour un usage éducatif et de démonstration
- Les performances dépendent de la puissance de calcul disponible (Ollama)
- L'agent utilise DuckDuckGo pour la recherche, qui peut avoir des limitations de taux
- Pour un usage en production, considérer l'ajout d'un système de cache et de rate limiting

## 📄 Licence

Ce projet est distribué sous licence MIT. Consultez `LICENSE` pour les détails.

## 👥 Auteurs

- **Alphonse Marçay** - [GitHub](https://github.com/amarcay)
- **Thomas Bourvon** - [GitHub](https://github.com/Thomas-Brvn)
- **Léo Charles** - [GitHub](https://github.com/leochrls)

---

**Note** : Ce projet a été développé dans le cadre d'un projet éducatif sur la détection de fake news.

