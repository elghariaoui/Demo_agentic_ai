# Agentic IA Demo

Petit projet de démonstration montrant l'utilisation de différents fournisseurs de LLMs (OpenAI, Ollama) et la génération d'images via des outils externes.

**But :** fournir des exemples pratiques pour appeler des LLMs, utiliser des outils de génération d'images, et intégrer les réponses (texte et images) dans un notebook Jupyter.
1. Utiliser un LLM (GPT ou llama) et répondre à une question. Le LLM génére une réponse avec le format texte
2. Utiliser le LLM GPT-5.2 pour créer une image selon la query demandée (ex : Générer une chat avec des lunettes qui code du Java)
3. Utiliser le LLM GPT-5.2 pour lire une image convertie en base64 afin d'expliquer le contenu 

**Fichiers principaux :**
- **README.md**: documentation (ce fichier).
- **agenticai.ipynb**: notebook d'exemples et tests (tokenisation, OpenAI, Ollama, génération d'images).
- **main.py**: point d'entrée minimal.
- **pyproject.toml**: dépendances du projet.
- **.env**: variables d'environnement (non committées normalement).

**Dépendances (extrait de `pyproject.toml`) :**
- `langchain`, `langchain-openai`, `langchain-ollama`, `python-dotenv`, `tiktoken`.

**Installation rapide**

1. Créez et activez un environnement virtuel (Windows PowerShell) :

```
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Installez les dépendances :

```
uv install   # utilise `uv` pour installer les dépendances depuis pyproject.toml
```

Remarque : le projet fournit `pyproject.toml`. Si vous préférez un autre outil, adaptez la méthode d'installation (ex. `pip install -r requirements.txt`, `poetry install`).

**Variables d'environnement**

Créez un fichier `.env` à la racine du projet avec au minimum :

```
OPENAI_API_KEY=sk-...
```

Assurez-vous de charger ces variables avant d'instancier les clients (le notebook utilise `load_dotenv(override=True)`).

**Exemples d'utilisation**

- Pour exécuter le notebook : ouvrez `agenticai.ipynb` dans Jupyter / VS Code et exécutez les cellules dans l'ordre.
- Pour tester un script simple :

```
python main.py
```

**Génération et affichage d'images**

Le notebook contient des exemples montrant comment :
- appeler un LLM via LangChain ou des clients spécifiques (OpenAI, Ollama),
- récupérer des images retournées en binaire (`image_bytes`) ou en base64 (`content_blocks`),
- décoder et afficher l'image dans le notebook et la sauvegarder sous `response_image.png`.




**Dépannage rapide**

- 401 / `invalid_api_key`: vérifiez que `OPENAI_API_KEY` contient une clé valide (depuis https://platform.openai.com/account/api-keys). Évitez les préfixes incorrects ou les clés tronquées.
- `ConnectError: [WinError 10061]`: connexion refusée — souvent lié à `ChatOllama` si le daemon Ollama local n'est pas démarré (endpoint par défaut `localhost:11434`). Démarrez Ollama ou commentez la partie Ollama.
- `Error: 403 Forbidden` pour `ollama run <model>`: certains modèles cloud (ex: `qwen3.5:cloud`) nécessitent un abonnement Ollama payant. Utilisez un modèle local gratuit (`mistral`, `llama2`, `gpt` selon disponibilité) ou abonnez-vous.

**Remarques**

- Ne commitez jamais vos clés dans le dépôt. Ajoutez `.env` à `.gitignore` (déjà présent normalement).
- Les APIs et SDKs évoluent : si un appel échoue, vérifiez la documentation du fournisseur et des versions des bibliothèques listées dans `pyproject.toml`.

Image générée depuis GPT-5.2

<img src="response_image.png" >

Image lue et expliquée par le LLM GPT-5.2

<img src="RAG_image.png" >