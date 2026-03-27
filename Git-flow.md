<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Git Flow</h1>
<p>Le projet suit rigoureusement le <strong>Git Flow</strong>. Aucun commit direct sur <code>main</code> n'est autorisé — tout passe par des Pull Requests.</p>
<hr>
<h2>Les branches</h2>

Branche | Rôle
-- | --
main | Code stable et déployé en production. Protégée.
develop | Branche d'intégration de toutes les fonctionnalités.
feature/nom-feature | Développement d'une fonctionnalité isolée.
release/v1.0 | Préparation de la mise en production.


<hr>
<h2>Schéma du workflow</h2>
<pre><code>feature/model-training ──┐
feature/preprocessing  ──┼──► develop ──► release/v1.0 ──► main
feature/gradio-app     ──┘
</code></pre>
<hr>
<h2>Règles de collaboration</h2>
<ul>
<li><strong>Jamais de commit direct sur <code>main</code></strong> — utiliser une Pull Request</li>
<li><strong>Une branche par fonctionnalité</strong> — nommée <code>feature/nom-explicite</code></li>
<li><strong>Les PR doivent passer le pipeline CI/CD</strong> avant d'être mergées</li>
<li><strong>Les messages de commit</strong> suivent la convention :
<ul>
<li><code>feat:</code> — nouvelle fonctionnalité</li>
<li><code>fix:</code> — correction de bug</li>
<li><code>chore:</code> — tâche de maintenance (dépendances, config...)</li>
<li><code>docs:</code> — documentation</li>
</ul>
</li>
</ul>
<hr>
<h2>Commandes utilisées</h2>
<h3>Créer une branche feature</h3>
<pre><code class="language-bash">git checkout develop
git pull origin develop
git checkout -b feature/model-training
</code></pre>
<h3>Travailler et committer</h3>
<pre><code class="language-bash">git add .
git commit -m "feat: add TF-IDF vectorization with bigrams"
</code></pre>
<h3>Pousser et créer une Pull Request</h3>
<pre><code class="language-bash">git push origin feature/model-training
# Puis sur GitHub : New Pull Request → feature/model-training → develop
</code></pre>
<h3>Merger develop dans main (via PR)</h3>
<pre><code class="language-bash"># Sur GitHub : New Pull Request → develop → main
# Le pipeline CI/CD se déclenche automatiquement
</code></pre>
<h3>Préparer une release</h3>
<pre><code class="language-bash">git checkout develop
git checkout -b release/v1.0
# Derniers ajustements, bump de version...
git checkout main
git merge release/v1.0
git tag v1.0
git push origin main --tags
</code></pre>
<hr>
<h2>Protection de la branche main</h2>
<p>La branche <code>main</code> est configurée avec les règles suivantes sur GitHub :</p>
<ul>
<li><strong>Require a pull request before merging</strong></li>
<li><strong>Require status checks to pass</strong> (le job <code>train-and-test</code> du CI/CD doit être vert)</li>
<li><strong>No direct pushes</strong></li>
</ul></body></html><!--EndFragment-->
</body>
</html>