# Foot TV

PWA de TV en ligne : chaînes YouTube en direct, flux HLS et section « TV en direct » alimentée par les listes publiques iptv-org (par pays ou catégorie).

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

## TV en direct
L'onglet « TV en direct » charge à la demande une liste publique de flux (iptv-org). Les flux sont ceux que les chaînes rendent accessibles ; certains sont coupés ou bloqués selon les pays.

## Économie de données
- Sélecteur « Qualité vidéo » (360p par défaut) pour les flux HLS.
- La lecture se met en pause quand tu quittes l'app.
- Les listes de TV sont gardées 24 h dans le téléphone.
- YouTube choisit sa qualité lui-même : la baisser dans le lecteur YouTube.
