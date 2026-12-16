# Générateur de shorts

Site statique (un seul fichier `index.html`, aucun serveur). Vous tapez un thème : il écrit le script par scènes, le titre, la description et les hashtags, prêts à copier ou à télécharger. **Rien n'est publié automatiquement.**

## Mettre le site en ligne avec GitHub Pages
1. Sur github.com : **New repository**, nom `shorts-generator`, **Public**, puis *Create repository*.
2. Sur la page du dépôt vide : lien **uploading an existing file**. Glissez `index.html` et `README.md`, puis **Commit changes**.
3. **Settings → Pages**. *Source* : **Deploy from a branch**, branche **main**, dossier **/ (root)**, puis **Save**.
4. Après environ 1 minute, l'adresse apparaît en haut de la page Pages : `https://VOTRE-PSEUDO.github.io/shorts-generator/`.

## Utilisation
1. Étape 1 : choisissez Gemini ou Claude, collez votre clé API, **Enregistrer**. La clé reste dans votre navigateur et n'est envoyée qu'à Google ou Anthropic.
2. Étape 2 : tapez un thème (ou laissez vide), **Générer un short**.
3. Si l'IA répond « modèle introuvable » : bouton **Lister les modèles Gemini**, puis choisissez-en un.

## Notes
- Le dépôt est public, mais il ne contient aucune clé : chaque visiteur doit mettre la sienne. Un dépôt privé avec GitHub Pages demande un abonnement GitHub payant.
- L'historique est gardé sur l'appareil (stockage local du navigateur).
