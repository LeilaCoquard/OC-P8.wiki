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

## index.html
Le fichier `index.html` est le point d'entrée de l'application. Les balises de départ sont présentes dans ce fichier. Il fait appel aux fichiers de style css ainsi qu'un fichier javascript permettant l'animation de l'application et l'interaction utilisateur.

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
Le fichier `model.js` initialise le modèle, qui récupère et gère les informations de la base `store.js` et le renvoie au contrôleur `controller.js`.

* `Model` : Créé une nouvelle instance de model
* `Model.prototype.create` : Créé un nouveau modèle
* `Model.prototype.read` : Trouve un ou plusieurs modèles à partir d'une requête.
* `Model.prototype.update` : Met à jour un modèle à partir de nouvelles données envoyées
* `Model.prototype.remove` : Supprime un modèle
* `Model.prototype.removeAll` : Supprime tous les modèles
* `Model.prototype.getCount` : Compte le nombre de todo

## template.js
Le fichier `template.js` permet de définir des templates / structures HTML à afficher.

* `Template` : Définit un template par défaut
* `Template.prototype.show` : Crée un template à partir du template par défaut et en y injectant des données
* `Template.prototype.itemCounter` : Affiche un compteur du nombre de tâches restant à effectuer
* `Template.prototype.clearCompletedButton` : Gère l'affichage du bouton "Clear completed"

## view.js
Le fichier `view.js` permet l'affichage de l'application, en récupérant les données envoyées par le contrôleur et en les affichant en utilisant les templates.

* `View` : Définit une vue à partir du template et en utilisant le CSS
* `View.prototype._removeItem` : Supprime un item de la todo
* `View.prototype._clearCompletedButton` : Affiche ou cache le bouton "Clear completed"
* `View.prototype._setFilter` : Indique le bouton de filtre sélectionné
* `View.prototype._elementComplete` : Barre un item (ou l'inverse)
* `View.prototype._editItem` : Affiche l'édition de l'intitulé d'un item
* `View.prototype._editItemDone` : Affiche un item après modification
* `View.prototype.render` : Permet de retourner
  * `showEntries` : Affiche les items
  * `removeItem` : Supprime un item
  * `updateElementCount` : Met à jour le nombre d'item
  * `clearCompletedButton` : Met à jour le bouton "Clear completed"
  * `contentBlockVisibility` : Affiche / masque le "footer" de la todolist
  * `toggleAll` : Vérifie tous les items
  * `setFilter` : Gère l'affichage des filtres
  * `clearNewTodo` : Vide le champ texte principal de la todo-list
  * `elementComplete` : Gère l'affichage d'une tâche complétée
  * `editItem` : Gère l'affichage d'une tâche en cours de modification
  * `editItemDone` : Gère l'affichage d'une tâche qui vient d'être modifiée
* `View.prototype._itemId` : Récupère l'ID d'une tâche
* `View.prototype._bindItemEditDone` : Ecoute l'évènement effectué d'édition d'une tâche
* `View.prototype._bindItemEditCancel` : Ecoute l'évènement annulé d'édition d'une tâche
* `View.prototype.bind` : Ecoute un évènement, qui effectue un rendu

## controller.js
Le fichier `controller.js` fait le lien entre le modèle et la vue.

* `Controller` : Crée un contrôleur
* `Controller.prototype.setView` : Initialise une vue
* `Controller.prototype.showAll` : Affiche toutes les tâches
* `Controller.prototype.showActive` : Affiche toutes les tâches actives ("à faire")
* `Controller.prototype.showCompleted` : Affiche toutes les tâches complétées
* `Controller.prototype.addItem` : Ajoute une tâche
* `Controller.prototype.editItem` : Modifie une tâche
* `Controller.prototype.editItemSave` : Enregistre la modification d'une tâche
* `Controller.prototype.editItemCancel` : Annule la modification d'une tâche
* `Controller.prototype.removeItem` : Supprime une tâche
* `Controller.prototype.removeCompletedItems` : Supprime toutes les tâches complétées
* `Controller.prototype.toggleComplete` : Coche ou décoche une tâche
* `Controller.prototype.toggleAll` : Coche ou décoche toutes les tâches
* `Controller.prototype._updateCount` : Met à jour le nombre de tâches
* `Controller.prototype._filter` : Filtre les tâches selon leur état
* `Controller.prototype._updateFilterState` : Met à jour l'état coché

## ControllerSpec.js & SpecRunner.html
Le fichier `ControllerSpec.js` qui se trouve dans le dossier `test` recense tous les tests unitaires.

Pour vérifier la validité des tests, lancez le fichier `SpecRunner.html`.

![test_jasmine](https://user-images.githubusercontent.com/45423105/86917789-fcf3ac80-c125-11ea-9bde-5ad6a7f7dfe6.png)
