# Portail étudiant

Page unique (HTML/CSS/JS, sans build) : tableau de bord, cours, horaire et relevé de notes (Signets).

## Publier sur GitHub Pages

1. Crée un dépôt GitHub et dépose `index.html` et ce `README.md` à la racine.
2. Settings → Pages → Source : *Deploy from a branch* → branche `main`, dossier `/ (root)`.
3. Le site sera disponible à `https://<ton-compte>.github.io/<nom-du-dépôt>/`.

## Données

Les données de départ sont intégrées dans `index.html` (constante `SEED`). Les modifications faites dans la page sont gardées dans le navigateur (localStorage). Pour changer les données de départ pour tout le monde, modifie `SEED`.
