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

* `Todo` : génère la todo-list et tous ses composants
* `setView`: gère le chargement de la vue

## helpers.js
Le fichier `helpers.js` regroupe des fonctions génériques, telles que celles contenu dans jQuery par exemple, mais plus spécifique à l'application et donc moins lourd.

## store.js
Le fichier `store.js` permet de créer la base de données, stockée dans le LocalStorage du navigateur. 

* `Store` : Crée une base de données dans le LocalStorage du navigateur, si elle n'existe pas déjà
* `Store.prototype.find` : Retourne les items de la base de données à partir d'une requête
* `Store.prototype.findAll` : Retourne tous les items de la base
* `Store.prototype.save` : Enregistre un nouvel item, ou met à jour un item déjà existant
* `Store.prototype.remove` : Supprime un item de la base
* `Store.prototype.drop` : Efface toute la base

## model.js
Le fichier model.js` initialise le modèle, qui récupère et gère les informations de la base `store.js` et le renvoie au contrôleur `controller.js`.

* `Model` : Créé une nouvelle instance de model
* `Model.prototype.create` : Créé un nouveau modèle
* `Model.prototype.read` : Trouve un ou plusieurs modèles à partir d'une requête.
* `Model.prototype.update` : Met à jour un modèle à partir de nouvelles données envoyées
* `Model.prototype.remove` : Supprime un modèle
* `Model.prototype.removeAll` : Supprime tous les modèles
* `Model.prototype.getCount` : Compte le nombre de todo

## template.js

## view.js

## controller.js
Le fichier `controller.js` fait le lien entre le modèle et la vue.
