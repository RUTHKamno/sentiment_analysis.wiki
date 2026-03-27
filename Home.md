Welcome to the sentiment_analysis wiki!
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>B2W Sentiment Analysis — Pipeline MLOps</h1>
<blockquote>
<p>Projet réalisé dans le cadre du <strong>TP Final Git/GitHub — Master 2 IABD 2026</strong>
Groupe : kamcheruth, Membre 2, Membre 3</p>
</blockquote>
<hr>
<h2>Présentation du projet</h2>
<p>Ce projet implémente un pipeline <strong>MLOps complet</strong> pour un modèle de classification de sentiment sur des avis produits en <strong>portugais brésilien</strong> (dataset B2W/Buscape).</p>
<p>L'objectif est d'industrialiser un modèle de Machine Learning en appliquant les meilleures pratiques de :</p>
<ul>
<li>Versionnement du code (Git Flow)</li>
<li>Sécurité (Git LFS, pre-commit hooks, GitHub Secrets)</li>
<li>Automatisation (GitHub Actions CI/CD)</li>
<li>Déploiement (Hugging Face Hub + Spaces)</li>
</ul>
<hr>
<h2>Le modèle</h2>

Élément | Détail
-- | --
Tâche | Classification de sentiment (positif / négatif)
Langue | Portugais brésilien
Dataset | Buscape / B2W (~13 000 avis)
Pré-traitement | Lowercase, suppression accents/stopwords/ponctuation, stemming RSLP
Vectorisation | TF-IDF (100 features, bigrammes)
Modèle | Logistic Regression (lbfgs)
Accuracy | ~80% sur le jeu de test


<hr>
<h2>Architecture technique</h2>
<pre><code>mon-repo/
├── .github/workflows/main.yml   → Pipeline CI/CD
├── src/
│   ├── train.py                 → Entraînement du modèle
│   ├── upload_to_hub.py         → Upload sur HF Hub
│   └── update_space.py          → Déploiement HF Space
├── app/
│   └── app.py                   → Interface Gradio
├── tests/
│   └── test_model.py            → Tests unitaires pytest
├── data/
│   └── buscape.csv              → Dataset (Git LFS)
├── models/
│   ├── model.pkl                → Modèle entraîné (Git LFS)
│   └── vectorizer.pkl           → Vectoriseur (Git LFS)
└── requirements.txt
</code></pre>
<hr>
<h2>Pages du Wiki</h2>
<ul>
<li>[[Installation]] — Installer et lancer le projet en local</li>
<li>[[Git Flow]] — Workflow de branches et règles de collaboration</li>
<li>[[Git LFS et Sécurité]] — Gestion des gros fichiers et sécurité</li>
<li>[[Pipeline CI/CD]] — Automatisation avec GitHub Actions</li>
<li>[[Déploiement Hugging Face]] — HF Hub et HF Spaces</li>
</ul>
<hr>
<h2>Liens utiles</h2>
<ul>
<li><a href="https://github.com/kamcheruth/b2w-sentiment-analysis">Repo GitHub</a></li>
<li><a href="https://huggingface.co/kamcheruth/b2w_sentiment_analysis">Modèle sur HF Hub</a></li>
<li><a href="https://huggingface.co/spaces/kamcheruth/b2w_sentiment_analysis_app">App Gradio sur HF Spaces</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># B2W Sentiment Analysis — Pipeline MLOps

> Projet réalisé dans le cadre du **TP Final Git/GitHub — Master 2 IABD 2026**
> Groupe : kamcheruth, Membre 2, Membre 3

---

## Présentation du projet

Ce projet implémente un pipeline **MLOps complet** pour un modèle de classification de sentiment sur des avis produits en **portugais brésilien** (dataset B2W/Buscape).

L'objectif est d'industrialiser un modèle de Machine Learning en appliquant les meilleures pratiques de :
- Versionnement du code (Git Flow)
- Sécurité (Git LFS, pre-commit hooks, GitHub Secrets)
- Automatisation (GitHub Actions CI/CD)
- Déploiement (Hugging Face Hub + Spaces)

---

## Le modèle

| Élément | Détail |
|---|---|
| **Tâche** | Classification de sentiment (positif / négatif) |
| **Langue** | Portugais brésilien |
| **Dataset** | Buscape / B2W (~13 000 avis) |
| **Pré-traitement** | Lowercase, suppression accents/stopwords/ponctuation, stemming RSLP |
| **Vectorisation** | TF-IDF (100 features, bigrammes) |
| **Modèle** | Logistic Regression (lbfgs) |
| **Accuracy** | ~80% sur le jeu de test |

---

## Architecture technique

```
mon-repo/
├── .github/workflows/main.yml   → Pipeline CI/CD
├── src/
│   ├── train.py                 → Entraînement du modèle
│   ├── upload_to_hub.py         → Upload sur HF Hub
│   └── update_space.py          → Déploiement HF Space
├── app/
│   └── app.py                   → Interface Gradio
├── tests/
│   └── test_model.py            → Tests unitaires pytest
├── data/
│   └── buscape.csv              → Dataset (Git LFS)
├── models/
│   ├── model.pkl                → Modèle entraîné (Git LFS)
│   └── vectorizer.pkl           → Vectoriseur (Git LFS)
└── requirements.txt
```

---

## Pages du Wiki

- [[Installation]] — Installer et lancer le projet en local
- [[Git Flow]] — Workflow de branches et règles de collaboration
- [[Git LFS et Sécurité]] — Gestion des gros fichiers et sécurité
- [[Pipeline CI/CD]] — Automatisation avec GitHub Actions
- [[Déploiement Hugging Face]] — HF Hub et HF Spaces

---

## Liens utiles

- [[Repo GitHub](https://github.com/kamcheruth/b2w-sentiment-analysis)](https://github.com/kamcheruth/b2w-sentiment-analysis)
- [[Modèle sur HF Hub](https://huggingface.co/kamcheruth/b2w_sentiment_analysis)](https://huggingface.co/kamcheruth/b2w_sentiment_analysis)
- [[App Gradio sur HF Spaces](https://huggingface.co/spaces/kamcheruth/b2w_sentiment_analysis_app)](https://huggingface.co/spaces/kamcheruth/b2w_sentiment_analysis_app)