# Shirogane Universe — Site officiel

Site vitrine statique et responsive consacré à **Shirogane Universe**.

## Structure

- `index.html` — contenu et structure de la page
- `styles.css` — identité visuelle, responsive et animations
- `script.js` — navigation mobile, apparitions au défilement et fond stellaire
- `favicon.svg` — icône du site
- `.nojekyll` — compatibilité GitHub Pages

## Publication avec GitHub Pages

1. Créer un dépôt public, par exemple `shirogane-universe`.
2. Ajouter tous les fichiers à la racine de la branche `main`.
3. Ouvrir **Settings → Pages**.
4. Dans **Build and deployment**, sélectionner **Deploy from a branch**.
5. Choisir la branche `main`, dossier `/ (root)`, puis enregistrer.

L’adresse sera généralement :

`https://<nom-utilisateur>.github.io/shirogane-universe/`

## Principes éditoriaux

- aucune image générée ;
- contenu public sans spoilers majeurs ;
- progression par paliers de Souffles ;
- séparation entre informations publiques et archives de fin de série.


## Mise à jour encyclopédie

Ajout de 15 fiches interactives, recherche, filtres, citations, anecdotes et protection anti-spoilers.


## Wiki Android des dix tomes

Le [wiki Shirogane Universe](wiki/README.md) ajoute 177 dossiers, une application Android hors connexion et un index de 1 259 chapitres et bonus (1 225 pour les neuf tomes principaux et 34 pour le tome spin-off), soit 8 791 pages PDF (8 367 + 424). Le code et les synthèses sont publiés dans `wiki/`. Le texte intégral des tomes et l’APK qui le contient restent dans la version privée fournie à l’auteur.

Les compteurs publics portent sur les dix tomes et sont actualisés à chaque exécution de `wiki/scripts/compile_wiki.py` après extraction des PDF. Les 26 Souffles restent le découpage des paliers de lecture du site, distinct du décompte des tomes.
