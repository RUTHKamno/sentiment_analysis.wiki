<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Git LFS et Sécurité</h1>
<h2>Git LFS — Gestion des fichiers volumineux</h2>
<p>Les modèles ML et les datasets sont trop lourds pour Git standard. <strong>Git LFS</strong> (Large File Storage) les stocke séparément tout en gardant des pointeurs dans le repo.</p>
<h3>Fichiers trackés par LFS</h3>

Type | Fichier | Raison
-- | -- | --
.pkl | models/model.pkl, models/vectorizer.pkl | Modèles entraînés
.csv | data/buscape.csv | Dataset (~50MB)
.h5 | Futurs modèles deep learning | Poids de réseaux de neurones
.pt | Futurs modèles PyTorch | Poids de réseaux de neurones

</body></html><!--EndFragment-->
</body>
</html>