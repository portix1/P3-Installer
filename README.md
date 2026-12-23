# P3-Installer

Installer un site [P3](https://github.com/portix1/P3) avec un seul fichier. *English below.*

## Français

1. Chez votre hébergeur, sélectionnez PHP 8.2 ou plus récent.
2. Téléchargez [`p3-installer.php`](https://github.com/portix1/P3-Installer/releases/latest/download/p3-installer.php) et déposez-le seul dans un dossier vide.
3. Ouvrez-le aussitôt dans votre navigateur (`https://votresite/p3-installer.php`) et suivez les écrans.

L'installeur télécharge la dernière version de P3, vérifie sa signature, installe les fonctions et le thème choisis, crée le site, puis s'efface. Il est réservé au premier navigateur qui l'ouvre et se ferme une heure après son dépôt : en cas de blocage, déposez le fichier à nouveau.

**Erreur 500 dès l'ouverture ?** Si le dossier se trouve à l'intérieur d'un autre site P3 (cas fréquent d'un sous-domaine), créez-y un fichier `.htaccess` contenant la seule ligne `RewriteEngine On`.

## English

1. In your hosting panel, select PHP 8.2 or newer.
2. Download [`p3-installer.php`](https://github.com/portix1/P3-Installer/releases/latest/download/p3-installer.php) and upload it, alone, to an empty folder.
3. Open it right away in your browser (`https://yoursite/p3-installer.php`) and follow the screens.

The installer downloads the latest P3, checks its signature, installs the features and theme you choose, creates the site, then deletes itself. It is reserved to the first browser that opens it and closes one hour after upload: if you are stuck, upload the file again.

**Error 500 as soon as you open it?** If the folder sits inside another P3 site (common for a sub-domain), create in it a `.htaccess` file containing the single line `RewriteEngine On`.

## Vérification / Verification

`p3-installer-X.Y.Z.sig` signe `p3-installer-X.Y.Z.sha256` avec la même clé que P3 / is made with the same key as P3 ([procédure](https://github.com/portix1/P3/blob/main/SIGNED-RELEASES.md)).

Licence : GPL-3.0-or-later.
