# Introduction

Cette application a été développée en html/css/javascript.

Elle a une structure MVC : Model-Vue-Controller.

Les données sont enregistrées via localStorage, par une mise en cache.

# Installation 

- Télécharger le projet
- Installer npm, si besoin
- Lancer la commande "npm install" pour installer l'ensemble des modules

# Arborescence des fichiers

L'arborescence suivante présente les dossiers et fichiers du projet:

![arborescence](https://user-images.githubusercontent.com/45423105/86642586-4df78980-bfdc-11ea-91f1-605f88d829f2.png)

Le fichier `index.html` est le point d'entrée de notre application. Il contient les balises html et les appels aux scripts javascript.

Le dossier `js` contient les fichiers javascript qui permettent de rendre l'application dynamique.

Le dossier `node_modules` contient les fichiers des librairies utilisées ainsi que le framework de test unitaire Jasmine.

Le dossier `test` contient les tests unitaires qui utilise Jasmine.

# Détails des fichiers

## app.js
Dans le fichier `app.js`, l'application s'initialise: stockage, modèle, template, vue, contrôleur. 
La mise à jour de la vue s'effectue ici au chargement de la page et à chaque changement d'url.

* `Todo` : génère la todo-list et tous ses composants.
* `setView`: gère le chargement de la vue




Elle crée une instance du model qui permettra d'interagir avec les données (créer, lire, mettre à jour, efface). Le template html de base d'un todo est définit ici, et la view par défaut est attachée à ce template. (dans ce projet, la view ne contient pas de HTML, tout est dans le template.js) Le controller fait alors le lien entre le model et la view.
setView : gère le chargement de la view en fonction de l'url actuelle. Cette fonction est appelée au chargement de la page, mais également lorsque le hashtag de l'url change.