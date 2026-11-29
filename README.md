# Foot TV

PWA de TV en ligne pour le football : chaînes YouTube en direct et flux HLS.

## Fichiers
- `index.html` : l'application (liste des chaînes, lecteur, favoris)
- `manifest.json` : informations d'installation de la PWA
- `sw.js` : service worker (mise en cache de l'application)
- `icon.svg` : icône

## Déploiement
1. Dépose ces fichiers à la racine du dépôt GitHub.
2. Sur Netlify, choisis « Import from Git » et sélectionne le dépôt (pas de commande de build, dossier de publication : racine).
3. Ouvre le site en HTTPS sur le téléphone, puis « Ajouter à l'écran d'accueil ».

## Ajouter des chaînes
- Dans l'app : « Ajouter une chaîne », puis coller un lien YouTube (`youtube.com/channel/UC…`, vidéo ou direct) ou un flux `.m3u8`.
- Dans le code : modifier le tableau `DEFAULTS` au début du script de `index.html`.

N'utilise que des flux que tu as le droit de diffuser.
