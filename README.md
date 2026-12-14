# DACIM

DACIM rassemble les rapports de vos outils d'audit (Active Directory, cloud,
infrastructure) dans un seul tableau de bord : ce qui est à corriger d'abord,
ce qui a progressé d'un scan à l'autre, et les rapports PDF qui vont avec.

Ce dépôt sert à télécharger l'outil. Il s'installe sur votre poste, avec
Docker, et tout y reste : rien n'est envoyé à l'extérieur.

## Installer

Il vous faut Docker Desktop, installé et démarré (Windows, macOS), ou Docker
(Linux).

1. Téléchargez le fichier `DACIM-installation-vX.Y.Z.zip` de la
   [dernière version](../../releases/latest) et dézippez-le.
2. Depuis le dossier `dacim` :
   - Windows, dans PowerShell :
     `powershell -ExecutionPolicy Bypass -File .\installer.ps1`
   - macOS ou Linux : `bash installer.sh`
3. Notez le mot de passe affiché, puis ouvrez <http://localhost:8443>
   (identifiant : `admin`).

Le fichier `LISEZ-MOI.txt` du zip reprend ces étapes et les cas particuliers
(port déjà pris, mot de passe perdu, mise à jour).

## Licence

Sans licence, l'outil s'ouvre en lecture seule : on peut se connecter, pas
importer de rapport.

Pour recevoir la vôtre, envoyez à <contact@dacim.fr> l'identifiant de votre
installation, affiché dans Paramètres › Espaces › Licence. Vous collez ensuite
au même endroit le texte que nous vous renvoyons, et l'import s'ouvre.

## Mettre à jour

Chaque nouvelle version est publiée ici, avec ses nouveautés. Le
`LISEZ-MOI.txt` explique comment passer de l'une à l'autre : une sauvegarde
est faite avant, et l'ancienne version revient seule si la nouvelle ne démarre
pas.

## Une question

<contact@dacim.fr> · [dacim.fr](https://dacim.fr)
