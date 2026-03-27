<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Pipeline CI/CD</h1>
<p>Le pipeline est défini dans <code>.github/workflows/main.yml</code> et se déclenche automatiquement à chaque <strong>Pull Request vers <code>develop</code> ou <code>main</code></strong>, et à chaque <strong>push sur <code>main</code></strong>.</p>
<hr>
<h2>Déclencheurs</h2>
<pre><code class="language-yaml">on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [main]
</code></pre>
<hr>
<h2>Les 3 jobs</h2>
<h3>Job 1 — <code>train-and-test</code></h3>
<p>S'exécute sur toutes les branches.</p>

Étape | Commande | Description
-- | -- | --
Checkout | actions/checkout@v4 | Récupère le code
Python | actions/setup-python@v5 | Installe Python 3.10
Dépendances | pip install -r requirements.txt | Installe les packages
Entraînement | python src/train.py | Produit models/model.pkl
Tests | pytest tests/ -v | Valide les métriques du modèle


<hr>
<h2>Configurer Gmail</h2>
<ol>
<li>Activer la <strong>validation en 2 étapes</strong> sur le compte Google</li>
<li>Aller sur <a href="https://myaccount.google.com/apppasswords">myaccount.google.com/apppasswords</a></li>
<li>Créer un mot de passe pour "Mail"</li>
<li>Copier les 16 caractères → valeur de <code>SMTP_PASSWORD</code></li>
</ol>
<hr>
<h2>Lire les logs</h2>
<p>En cas d'échec, aller dans l'onglet <strong>Actions</strong> du repo GitHub → cliquer sur le workflow → développer le job qui a échoué pour voir les logs détaillés.</p></body></html><!--EndFragment-->
</body>
</html># Pipeline CI/CD

Le pipeline est défini dans `.github/workflows/main.yml` et se déclenche automatiquement à chaque **Pull Request vers `develop` ou `main`**, et à chaque **push sur `main`**.

---

## Déclencheurs

```yaml
on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [main]
```

---

## Les 3 jobs

### Job 1 — `train-and-test`

S'exécute sur toutes les branches.

| Étape | Commande | Description |
|---|---|---|
| Checkout | `actions/checkout@v4` | Récupère le code |
| Python | `actions/setup-python@v5` | Installe Python 3.10 |
| Dépendances | `pip install -r requirements.txt` | Installe les packages |
| Entraînement | `python src/train.py` | Produit `models/model.pkl` |
| Tests | `pytest tests/ -v` | Valide les métriques du modèle |

**Seuils de validation :**
- Accuracy globale >= **80%**
- Précision classe négative >= **75%**
- Précision classe positive >= **75%**

Si un test échoue → le job est marqué `failure` et le déploiement est bloqué.

---

### Job 2 — `notify`

S'exécute **toujours** (même si Job 1 échoue) grâce à `if: always()`.

Envoie un email à toute l'équipe via **dawidd6/action-send-mail** et Gmail SMTP :

- **Email de succès** → subject : `✅ [CI/CD] Tests passés`
- **Email d'échec** → subject : `❌ [CI/CD] Tests échoués` + lien vers les logs

```yaml
- uses: dawidd6/action-send-mail@v3
  with:
    server_address: smtp.gmail.com
    server_port: 465
    secure: true
    username: ${{ secrets.SMTP_USER }}
    password: ${{ secrets.SMTP_PASSWORD }}
    to: ${{ secrets.SMTP_RECIPIENTS }}
```

---

### Job 3 — `deploy`

S'exécute **uniquement** si :
- Job 1 = `success`
- Branche = `main`

```yaml
if: needs.train-and-test.result == 'success' && github.ref == 'refs/heads/main'
```

Pour chacun des 3 membres de l'équipe :

1. **`upload_to_hub.py`** — uploade `model.pkl` et `vectorizer.pkl` sur le HF Hub du membre
2. **`update_space.py`** — uploade `app.py` sur le HF Space du membre + configure la variable `HF_REPO`

---

## Secrets GitHub nécessaires

Aller dans **Settings → Secrets and variables → Actions** :

| Secret | Valeur |
|---|---|
| `HF_TOKEN_1` | Token HF de kamcheruth |
| `HF_REPO_1` | `kamcheruth/b2w_sentiment_analysis` |
| `HF_SPACE_REPO_1` | `kamcheruth/b2w_sentiment_analysis_app` |
| `HF_TOKEN_2` | Token HF du membre 2 |
| `HF_REPO_2` | `membre2/b2w_sentiment_analysis` |
| `HF_SPACE_REPO_2` | `membre2/b2w_sentiment_analysis_app` |
| `HF_TOKEN_3` | Token HF du membre 3 |
| `HF_REPO_3` | `membre3/b2w_sentiment_analysis` |
| `HF_SPACE_REPO_3` | `membre3/b2w_sentiment_analysis_app` |
| `SMTP_USER` | Adresse Gmail expéditrice |
| `SMTP_PASSWORD` | Mot de passe d'application Gmail (16 chars) |
| `SMTP_RECIPIENTS` | Les 3 adresses séparées par des virgules |

---

## Configurer Gmail

1. Activer la **validation en 2 étapes** sur le compte Google
2. Aller sur [[myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)](https://myaccount.google.com/apppasswords)
3. Créer un mot de passe pour "Mail"
4. Copier les 16 caractères → valeur de `SMTP_PASSWORD`

---

## Lire les logs

En cas d'échec, aller dans l'onglet **Actions** du repo GitHub → cliquer sur le workflow → développer le job qui a échoué pour voir les logs détaillés.