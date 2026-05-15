# Agentic IA Demo

Petit projet de démonstration montrant l'utilisation de différents fournisseurs de LLMs (OpenAI, Ollama) et la génération d'images via des outils externes.

**But :** fournir des exemples pratiques pour appeler des LLMs, utiliser des outils de génération d'images, et intégrer les réponses (texte et images) dans un notebook Jupyter.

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

Exemples d'extraction d'images et debug

Exemple d'extraction (binaire ou base64) depuis l'objet `resp` retourné par le SDK :

```python
# récupération depuis resp.artifact (binary) ou resp.additional_kwargs
image_data = None
if hasattr(resp, 'artifact') and resp.artifact:
	image_data = resp.artifact[0].get('image_bytes')

# ou base64 dans resp.content_blocks
if image_data is None and hasattr(resp, 'content_blocks') and resp.content_blocks:
	image_data = resp.content_blocks[0].get('base64')

from PIL import Image
import io, base64

if isinstance(image_data, str):
	image_bytes = base64.b64decode(image_data)
else:
	image_bytes = image_data

image = Image.open(io.BytesIO(image_bytes))
image.save('response_image.png')
display(image)
```

Affichage détaillé de `resp` (format JSON) pour debugging :

```python
import json, base64

def to_serializable(v):
	try:
		json.dumps(v)
		return v
	except TypeError:
		if isinstance(v, (bytes, bytearray)):
			return base64.b64encode(v).decode('utf-8')
		return str(v)

resp_json = {
	'type': type(resp).__name__,
	'content': getattr(resp, 'content', None),
	'additional_kwargs': to_serializable(getattr(resp, 'additional_kwargs', None)),
	'artifact': to_serializable(getattr(resp, 'artifact', None)),
	'content_blocks': to_serializable(getattr(resp, 'content_blocks', None)),
}

print(json.dumps(resp_json, indent=2, ensure_ascii=False))
```


**Dépannage rapide**

- 401 / `invalid_api_key`: vérifiez que `OPENAI_API_KEY` contient une clé valide (depuis https://platform.openai.com/account/api-keys). Évitez les préfixes incorrects ou les clés tronquées.
- `ConnectError: [WinError 10061]`: connexion refusée — souvent lié à `ChatOllama` si le daemon Ollama local n'est pas démarré (endpoint par défaut `localhost:11434`). Démarrez Ollama ou commentez la partie Ollama.
- `Error: 403 Forbidden` pour `ollama run <model>`: certains modèles cloud (ex: `qwen3.5:cloud`) nécessitent un abonnement Ollama payant. Utilisez un modèle local gratuit (`mistral`, `llama2`, `gpt` selon disponibilité) ou abonnez-vous.

**Remarques**

- Ne commitez jamais vos clés dans le dépôt. Ajoutez `.env` à `.gitignore` (déjà présent normalement).
- Les APIs et SDKs évoluent : si un appel échoue, vérifiez la documentation du fournisseur et des versions des bibliothèques listées dans `pyproject.toml`.

Si vous voulez, je peux :
- ajouter des exemples prêts à l'emploi dans `agenticai.ipynb` (cellules formatées),
- créer un petit script `run_image_example.py` pour automatiser la génération et l'affichage d'images.

