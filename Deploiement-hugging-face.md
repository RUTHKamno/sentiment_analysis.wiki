<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Déploiement Hugging Face</h1>
<p>Le déploiement sur Hugging Face est entièrement automatisé via le Job 3 du pipeline CI/CD. Il se déclenche uniquement quand les tests passent sur la branche <code>main</code>.</p>
<hr>
<h2>Architecture du déploiement</h2>
<pre><code>GitHub Actions (Job 3)
│
├── upload_to_hub.py
│     └── uploade model.pkl + vectorizer.pkl
│           └── sur HF Hub (repo modèle)
│
└── update_space.py
      ├── uploade app.py + requirements.txt
      │     └── sur HF Space
      └── configure HF_REPO comme variable du Space
            └── app.py sait où télécharger le modèle
</code></pre>
<hr>
<h2>HF Hub — Repo modèle</h2>
<p>Le repo modèle stocke les fichiers entraînés.</p>

Membre | URL
-- | --
kamcheruth | https://huggingface.co/kamcheruth/b2w_sentiment_analysis
Membre 2 | https://huggingface.co/membre2/b2w_sentiment_analysis
Membre 3 | https://huggingface.co/membre3/b2w_sentiment_analysis


<p><strong>Fichiers uploadés sur le Space :</strong></p>
<ul>
<li><code>app.py</code> — l'interface Gradio</li>
<li><code>requirements.txt</code> — les dépendances</li>
</ul>
<p><strong>Ce qui n'est PAS uploadé sur le Space :</strong></p>
<ul>
<li><code>model.pkl</code> et <code>vectorizer.pkl</code> — l'app les télécharge elle-même depuis le HF Hub au démarrage via <code>hf_hub_download</code></li>
</ul>
<p><strong>Script responsable :</strong> <code>src/update_space.py</code></p>
<hr>
<h2>Comment fonctionne app.py sur le Space</h2>
<p>Au démarrage du Space, <code>app.py</code> télécharge automatiquement le modèle depuis HF Hub :</p>
<pre><code class="language-python">from huggingface_hub import hf_hub_download

HF_REPO = os.environ.get("HF_REPO", "kamcheruth/b2w_sentiment_analysis")

model_path      = hf_hub_download(repo_id=HF_REPO, filename="model.pkl")
vectorizer_path = hf_hub_download(repo_id=HF_REPO, filename="vectorizer.pkl")

model      = pickle.load(open(model_path, "rb"))
vectorizer = pickle.load(open(vectorizer_path, "rb"))
</code></pre>
<p>La variable <code>HF_REPO</code> est configurée automatiquement sur le Space par <code>update_space.py</code> via <code>api.add_space_variable()</code>.</p>
<hr>
<h2>Déploiement manuel (si besoin)</h2>
<p>En cas de besoin de redéployer manuellement sans passer par le CI/CD :</p>
<pre><code class="language-bash"># Upload du modèle sur HF Hub
HF_TOKEN=xxx \
HF_REPO=kamcheruth/b2w_sentiment_analysis \
MODEL_DIR=models \
python src/upload_to_hub.py

# Mise à jour du Space
HF_TOKEN=xxx \
HF_SPACE_REPO=kamcheruth/b2w_sentiment_analysis_app \
HF_REPO=kamcheruth/b2w_sentiment_analysis \
python src/update_space.py
</code></pre>
<hr>
<h2>Créer un token Hugging Face</h2>
<ol>
<li>Aller sur <a href="https://huggingface.co/settings/tokens">huggingface.co/settings/tokens</a></li>
<li>Cliquer <strong>New token</strong></li>
<li>Choisir le rôle <strong>Write</strong></li>
<li>Copier le token → l'ajouter dans GitHub Secrets (<code>HF_TOKEN_1</code>, <code>HF_TOKEN_2</code>, <code>HF_TOKEN_3</code>)</li>
</ol></body></html><!--EndFragment-->
</body>
</html># Déploiement Hugging Face

Le déploiement sur Hugging Face est entièrement automatisé via le Job 3 du pipeline CI/CD. Il se déclenche uniquement quand les tests passent sur la branche `main`.

---

## Architecture du déploiement

```
GitHub Actions (Job 3)
│
├── upload_to_hub.py
│     └── uploade model.pkl + vectorizer.pkl
│           └── sur HF Hub (repo modèle)
│
└── update_space.py
      ├── uploade app.py + requirements.txt
      │     └── sur HF Space
      └── configure HF_REPO comme variable du Space
            └── app.py sait où télécharger le modèle
```

---

## HF Hub — Repo modèle

Le repo modèle stocke les fichiers entraînés.

| Membre | URL |
|---|---|
| kamcheruth | https://huggingface.co/kamcheruth/b2w_sentiment_analysis |
| Membre 2 | https://huggingface.co/membre2/b2w_sentiment_analysis |
| Membre 3 | https://huggingface.co/membre3/b2w_sentiment_analysis |

**Fichiers uploadés :**
- `model.pkl` — le modèle Logistic Regression entraîné
- `vectorizer.pkl` — le vectoriseur TF-IDF

**Script responsable :** `src/upload_to_hub.py`

```python
from huggingface_hub import HfApi, login
api = HfApi()
api.upload_file(
    path_or_fileobj="models/model.pkl",
    path_in_repo="model.pkl",
    repo_id="kamcheruth/b2w_sentiment_analysis",
    repo_type="model",
)
```

---

## HF Spaces — Interface Gradio

Le Space héberge l'application Gradio accessible publiquement.

| Membre | URL |
|---|---|
| kamcheruth | https://huggingface.co/spaces/kamcheruth/b2w_sentiment_analysis_app |
| Membre 2 | https://huggingface.co/spaces/membre2/b2w_sentiment_analysis_app |
| Membre 3 | https://huggingface.co/spaces/membre3/b2w_sentiment_analysis_app |

**Fichiers uploadés sur le Space :**
- `app.py` — l'interface Gradio
- `requirements.txt` — les dépendances

**Ce qui n'est PAS uploadé sur le Space :**
- `model.pkl` et `vectorizer.pkl` — l'app les télécharge elle-même depuis le HF Hub au démarrage via `hf_hub_download`

**Script responsable :** `src/update_space.py`

---

## Comment fonctionne app.py sur le Space

Au démarrage du Space, `app.py` télécharge automatiquement le modèle depuis HF Hub :

```python
from huggingface_hub import hf_hub_download

HF_REPO = os.environ.get("HF_REPO", "kamcheruth/b2w_sentiment_analysis")

model_path      = hf_hub_download(repo_id=HF_REPO, filename="model.pkl")
vectorizer_path = hf_hub_download(repo_id=HF_REPO, filename="vectorizer.pkl")

model      = pickle.load(open(model_path, "rb"))
vectorizer = pickle.load(open(vectorizer_path, "rb"))
```

La variable `HF_REPO` est configurée automatiquement sur le Space par `update_space.py` via `api.add_space_variable()`.

---

## Déploiement manuel (si besoin)

En cas de besoin de redéployer manuellement sans passer par le CI/CD :

```bash
# Upload du modèle sur HF Hub
HF_TOKEN=xxx \
HF_REPO=kamcheruth/b2w_sentiment_analysis \
MODEL_DIR=models \
python src/upload_to_hub.py

# Mise à jour du Space
HF_TOKEN=xxx \
HF_SPACE_REPO=kamcheruth/b2w_sentiment_analysis_app \
HF_REPO=kamcheruth/b2w_sentiment_analysis \
python src/update_space.py
```

---

## Créer un token Hugging Face

1. Aller sur [[huggingface.co/settings/tokens](https://huggingface.co/settings/tokens)](https://huggingface.co/settings/tokens)
2. Cliquer **New token**
3. Choisir le rôle **Write**
4. Copier le token → l'ajouter dans GitHub Secrets (`HF_TOKEN_1`, `HF_TOKEN_2`, `HF_TOKEN_3`)