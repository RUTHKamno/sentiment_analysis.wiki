<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Installation</h1>
<h2>Prérequis</h2>
<p>Avant de commencer, assure-toi d'avoir installé :</p>

Outil | Version minimale | Vérification
-- | -- | --
Python | 3.10+ | python --version
Git | 2.30+ | git --version
Git LFS | toute version | git lfs --version


<p>Exemple d'utilisation :</p>
<pre><code class="language-bash">DATA_PATH=/chemin/vers/buscape.csv MODEL_DIR=models python src/train.py
</code></pre></body></html><!--EndFragment-->
</body>
</html># Installation

## Prérequis

Avant de commencer, assure-toi d'avoir installé :

| Outil | Version minimale | Vérification |
|---|---|---|
| Python | 3.10+ | `python --version` |
| Git | 2.30+ | `git --version` |
| Git LFS | toute version | `git lfs --version` |

---

## 1. Cloner le repo

```bash
git clone https://github.com/kamcheruth/b2w-sentiment-analysis.git
cd b2w-sentiment-analysis
```

---

## 2. Initialiser Git LFS

Git LFS est nécessaire pour récupérer les fichiers volumineux (dataset CSV et modèles `.pkl`).

```bash
# Installer Git LFS sur la machine (une seule fois)
git lfs install

# Télécharger les fichiers LFS du repo
git lfs pull
```

---

## 3. Installer les dépendances Python

```bash
pip install -r requirements.txt
```

Contenu du `requirements.txt` :

```
pandas
scikit-learn
nltk
unidecode
huggingface_hub
gradio
pytest
scipy
flake8
black
pre-commit
```

---

## 4. Activer les hooks pre-commit

```bash
pre-commit install
```
copier le scripts des commits dans le hooks de github

Linux
cp scripts/pre-commit.sh .git/hooks/pre-commit
Windows
Copy-Item scripts/pre-commit.sh .git/hooks/pre-commit

À partir de maintenant, à chaque `git commit`, les vérifications suivantes s'exécutent automatiquement :
- **black** — reformatage du code
- **flake8** — vérification de la syntaxe
- **check-lfs-size** — bloque les fichiers > 5Mo non trackés par LFS

---

## 5. Entraîner le modèle

```bash
python src/train.py
```

Cela génère `models/model.pkl` et `models/vectorizer.pkl`.

---

## 6. Lancer les tests

```bash
pytest tests/ -v
```

Les tests vérifient que le modèle atteint une accuracy >= 80% sur le jeu de test.

---

## 7. Lancer l'interface Gradio en local

```bash
python app/app.py
```

L'interface est accessible sur [http://localhost:7860/](http://localhost:7860).

---

## Variables d'environnement disponibles

| Variable | Valeur par défaut | Usage |
|---|---|---|
| `DATA_PATH` | `data/buscape.csv` | Chemin vers le dataset |
| `MODEL_DIR` | `models` | Dossier de sauvegarde du modèle |

Exemple d'utilisation :

```bash
DATA_PATH=/chemin/vers/buscape.csv MODEL_DIR=models python src/train.py
```