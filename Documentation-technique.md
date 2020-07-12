# Introduction

Cette application a été développée en html/css/javascript.

Elle a une structure MVC : Modèle-vue-contrôleur ( Model-View-Controller ).

Les données sont enregistrées via le localStorage.

# Installation 

- Télécharger le projet
- Installer npm, si besoin
- Lancer la commande "npm install" pour installer l'ensemble des modules

# Arborescence des fichiers

L'arborescence suivante présente les dossiers et fichiers du projet:

![arborescence](https://user-images.githubusercontent.com/45423105/86642586-4df78980-bfdc-11ea-91f1-605f88d829f2.png)

Le fichier `index.html` est le point d'entrée de notre application. Il contient les balises html de départ et fait appel aux fichiers de style css ainsi qu'aux fichiers javascript, permettant l'animation de l'application et l'interaction utilisateur.

Le dossier `js` contient les fichiers javascript qui permettent de rendre l'application dynamique.

Le dossier `node_modules` contient les fichiers des librairies utilisées (ici les fichiers pour implémenter une application todolist de base) ainsi que le framework de test unitaire Jasmine. On retrouve ces `dependencies` dans le fichier `package.json`.

Le dossier `test` contient les tests unitaires qui utilise Jasmine.

# Détails des fichiers

## app.js
Dans le fichier `app.js`, l'application s'initialise: stockage des données, modèle, template, vue, contrôleur. 
La mise à jour de la vue s'effectue ici au chargement de la page et à chaque changement d'url.

* `Todo` : génère la todo-list et tous ses composants
* `setView`: gère le chargement de la vue

## helpers.js
Le fichier `helpers.js` regroupe des fonctions génériques, spécifiques à l'application et donc moins lourd qu'une library telle que jQuery.

* `qs` : (=querySelector) Récupère le premier élément parmi les descendants de l'élément sur lequel on l'invoque, ou du DOM, qui correspond au groupe de sélecteurs spécifiés
* `qsa` : (=querySelectorAll) Récupère tous les éléments parmi les descendants de l'élément sur lequel on l'invoque, ou du DOM, qui correspondent au groupe de sélecteurs spécifiés
* `$on` : Lie un écouteur d'évènement ( addEventListener ) à un élément
* `$delegate` : Lie un gestionnaire d'évènements à un élément
* `$parent` : Récupère le parent d'un élément html

## store.js
Le fichier `store.js` permet de créer la base de données, stockée dans le LocalStorage du navigateur. 

* `Store` : Crée une base de données dans le LocalStorage du navigateur, si elle n'existe pas déjà
* `Store.prototype.find` : Retourne les items de la base de données à partir d'une requête
* `Store.prototype.findAll` : Retourne tous les items de la base
* `Store.prototype.save` : Enregistre un nouvel item, ou met à jour un item déjà existant
* `Store.prototype.remove` : Supprime un item de la base
* `Store.prototype.drop` : Efface toute la base

## model.js
Le fichier `model.js` initialise le modèle, qui récupère et gère les informations de la base de données `store.js` et le renvoie au contrôleur `controller.js`.

* `Model` : Crée une nouvelle instance de modèle
* `Model.prototype.create` : Crée un nouveau modèle
* `Model.prototype.read` : Trouve un ou plusieurs modèles à partir d'une requête
* `Model.prototype.update` : Met à jour un modèle à partir de nouvelles données envoyées
* `Model.prototype.remove` : Supprime un modèle
* `Model.prototype.removeAll` : Supprime tous les modèles
* `Model.prototype.getCount` : Compte le nombre de tâches

## template.js
Le fichier `template.js` permet de définir des templates (=structures HTML) à afficher.

* `Template` : Définit un template par défaut
* `Template.prototype.show` : Crée un template à partir du template par défaut et en y injectant des données
* `Template.prototype.itemCounter` : Affiche un compteur du nombre de tâches restant à effectuer
* `Template.prototype.clearCompletedButton` : Gère l'affichage du bouton "Clear completed"

## view.js
Le fichier `view.js` permet l'affichage de l'application, en récupérant les données envoyées par le contrôleur et en les affichant en utilisant les templates.

* `View` : Définit une vue à partir du template et en utilisant le CSS
* `View.prototype._removeItem` : Supprime une tâche de la todolist
* `View.prototype._clearCompletedButton` : Affiche ou cache le bouton "Clear completed"
* `View.prototype._setFilter` : Indique le bouton de filtre sélectionné
* `View.prototype._elementComplete` : Barre une tâche (ou l'inverse)
* `View.prototype._editItem` : Affiche l'édition d'une tâche
* `View.prototype._editItemDone` : Affiche une tâche après modification
* `View.prototype.render` : Permet de retourner
  * `showEntries` : Affiche les tâches
  * `removeItem` : Supprime une tâche
  * `updateElementCount` : Met à jour le nombre de tâches
  * `clearCompletedButton` : Met à jour le bouton "Clear completed"
  * `contentBlockVisibility` : Affiche / masque le "footer" de la todolist
  * `toggleAll` : Vérifie le statut de toutes les tâches
  * `setFilter` : Gère l'affichage des filtres
  * `clearNewTodo` : Vide le champ texte de la tâche
  * `elementComplete` : Gère l'affichage d'une tâche complétée
  * `editItem` : Gère l'affichage d'une tâche en cours de modification
  * `editItemDone` : Gère l'affichage d'une tâche qui vient d'être modifiée
* `View.prototype._itemId` : Récupère l'ID d'une tâche
* `View.prototype._bindItemEditDone` : Ecoute l'évènement effectué lors de l'édition d'une tâche
* `View.prototype._bindItemEditCancel` : Ecoute l'évènement annulé lors de l'édition d'une tâche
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
