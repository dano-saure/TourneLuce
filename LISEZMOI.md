# Tourne Luce, version web installable (iPhone et Android)

## Mettre l'app en ligne avec GitHub Pages
1. Sur github.com, crée un dépôt (par exemple `tourne-luce`).
2. Dans le dépôt : **Add file > Upload files**, dépose tous les fichiers de ce dossier (pas le dossier lui-même), puis **Commit changes**.
3. **Settings > Pages** : dans « Branch », choisis `main` et `/ (root)`, puis **Save**.
4. Après une ou deux minutes, l'adresse s'affiche en haut de la page Pages, du type `https://ton-pseudo.github.io/tourne-luce/`.

Un dépôt public rend l'app visible par toute personne qui a l'adresse. Les données des pratiquantes, elles, restent dans leur téléphone.

## L'installer sur iPhone
1. Ouvre l'adresse dans **Safari**.
2. Touche le bouton **Partager**, puis **Sur l'écran d'accueil**, puis **Ajouter**.
3. L'icône Tourne Luce apparaît : l'app s'ouvre en plein écran et marche aussi sans réseau.

## L'installer sur Android sans APK
Ouvre l'adresse dans Chrome, menu **⋮ > Installer l'application** (ou « Ajouter à l'écran d'accueil »).

## Mettre à jour sans perdre les données
Dans le même dépôt : **Add file > Upload files**, dépose les nouveaux fichiers (mêmes noms : ils remplacent les anciens), puis **Commit changes**. L'app se met à jour à la prochaine ouverture avec du réseau, et la progression reste dans le téléphone.
Ne renomme pas le dépôt et ne supprime pas l'icône de l'écran d'accueil : la progression est liée à l'adresse de l'app. Avec un compte e-mail, elle est aussi sauvegardée en ligne.

## Agenda synchronisé (1.4)
L'abonnement au Calendrier iPhone et l'import des cours du studio passent par un petit service gratuit (Cloudflare Workers, fichier `worker.js` fourni à part). Une fois installé, colle son adresse dans **Moi (en haut à droite) > Réglages techniques**.

## Transférer une progression
Dans **Moi** (en haut à droite) : « Copier mes données » sur l'ancienne version, puis « Importer une sauvegarde » sur la nouvelle.
