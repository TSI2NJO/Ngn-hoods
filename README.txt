MDG ODDS COLLECTOR 261 — PWA DE DEMARRAGE

CE QUE FAIT CETTE VERSION
- Application web installable (PWA).
- Enregistrement local IndexedDB : matchs, cotes horodatées, snapshots de classement, résultats.
- Les anciennes cotes ne sont pas écrasées.
- Export JSON et CSV, import JSON.
- Fonctionne hors ligne après premier chargement.

LIMITE IMPORTANTE
Cette PWA seule ne peut PAS lire automatiquement le contenu de bet261.mg, cliquer dans un autre site ou surveiller ses changements, car le navigateur applique la politique de même origine. Cette version permet la saisie manuelle et la base locale. Pour l'automatisation réelle, il faudra développer une extension Chromium compagnon ou une application Android native WebView avec un pont contrôlé. Ne pas contourner les protections ou conditions d'accès du site.

MISE EN LIGNE GRATUITE AVEC GITHUB PAGES
1. Depuis Chrome Android, crée un compte sur https://github.com
2. Crée un nouveau dépôt public nommé mdg-odds-collector.
3. Décompresse ce ZIP sur ton appareil.
4. Dans le dépôt GitHub, utilise Add file > Upload files et envoie index.html, style.css, app.js, manifest.webmanifest et sw.js à la racine.
5. Va dans Settings > Pages.
6. Dans Build and deployment, choisis Deploy from a branch, branche main, dossier /(root), puis Save.
7. Attends la publication et ouvre l'URL GitHub Pages fournie.
8. Dans Chrome Android, menu ⋮ > Ajouter à l'écran d'accueil / Installer l'application.

MODIFIER LE CODE
Tu peux modifier les fichiers directement dans GitHub (ouvrir le fichier, icône crayon, Commit changes) ou dans un environnement VS Code web.

UTILISATION
1. Ouvre l'application.
2. Crée un match.
3. Enregistre chaque sélection de cote avec son marché et sa phase.
4. Ajoute les classements des équipes.
5. Enregistre le score final en indiquant si observé, manuel ou simulé.
6. Va dans Données / Export et télécharge régulièrement le JSON.

SAUVEGARDE
Les données sont stockées dans le navigateur de l'appareil. Elles ne sont pas automatiquement synchronisées entre appareils. Exporte souvent le JSON et conserve-le en lieu sûr.
