# ShamS Automatisation : site web

Site d'une page de ShamS Automatisation, une offre de conseil en optimisation et automatisation de processus pour les PME de la Gaspésie et du Bas-Saint-Laurent.

## Fichiers

- `index.html` : tout le site (HTML, CSS et JavaScript dans un seul fichier)
- `img/martin.png` : portrait de la section À propos
- `robots.txt` : bloque les moteurs de recherche pendant la période de rétroaction

## Déploiement

Le site est hébergé sur Netlify (projet « shamsautomatisation », domaine shamsautomatisation.ca).

- Aucune commande de build
- Dossier publié : la racine du dépôt

## Publication

Chaque push sur la branche `main` publie le site automatiquement sur Netlify. Il n'y a rien d'autre à faire : Netlify récupère le dernier commit et met le site à jour en quelques instants.

Pour vérifier une publication, ouvrez Deploys dans Netlify. Si une publication échoue, utilisez Trigger deploy, puis Deploy site, pour relancer à partir du dernier commit.

## Version de travail

Le site est en révision. Il n'est pas indexé par Google : `index.html` contient la balise `noindex, nofollow` et `robots.txt` bloque tous les robots.

Au lancement officiel :

1. Retirer la balise `<meta name="robots" content="noindex, nofollow">` dans `index.html`
2. Remplacer le contenu de `robots.txt` par `User-agent: *` et `Allow: /`
3. Retirer le bandeau « Version de travail » en haut de la page
4. Ajouter les coordonnées et activer le formulaire
