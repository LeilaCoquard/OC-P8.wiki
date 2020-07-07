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
Le fichier `template.js` permet de définir des templates / structures HTML à afficher.

* `Template` : Défini un template par défaut
* `Template.prototype.show` : Crée un template à partir du template par défaut et en y injectant des données
* `Template.prototype.itemCounter` : Affiche un compteur du nombre de tâches restant à effectuer
* `Template.prototype.clearCompletedButton` : Gère l'affichage du bouton "Clear completed"

## view.js
Le fichier `view.js` permet l'affichage de l'application, en récupérant les données envoyées par le contrôleur et en les affichant en utilisant les templates.

View : Définit le template à utiliser et prépare les éléments à cibler via les class CSS.
View.prototype._removeItem : Supprimer un todo.
View.prototype._clearCompletedButton : Affiche ou cache le bouton "Clear completed".
View.prototype._setFilter : "Active" visuellement le bouton de filtre sélectionné.
View.prototype._elementComplete : Raye ou déraye un todo.
View.prototype._editItem : Gère l'affichage lors de l'édition du titre d'un todo existante.
View.prototype._editItemDone : Remet un affichage normal au todo qui vient d'être modifié.
View.prototype.render : Va, selon les paramètres utilisés, lancé une des fonctions suivantes.
showEntries : affiche les todos.
removeItem : retire un todo.
updateElementCount : met à jour le nombre de todos.
clearCompletedButton : mets à jour le bouton Clear completed.
contentBlockVisibility : affiche ou masque le "footer" de la todo-list.
toggleAll : Check tous les éléments.
setFilter : Gère l'affichage des filtres.
clearNewTodo : Vide le champ texte principal de la todo-list.
elementComplete : Gère l'affichage d'un todo complété.
editItem : Gère l'affichage d'un todo en cours de modification.
editItemDone : Gère l'affichage d'un todo dont la modification vient d'être terminée.
View.prototype._itemId : Récupère l'ID d'un todo.
View.prototype._bindItemEditDone : Gère l'affichage lors de la perte de focus du todo en cours d'édition.
View.prototype._bindItemEditCancel : Gère l'affichage du todo dont la modification est annulée.
View.prototype.bind : Attache un gestionnaire d'évènement, avec des évènements javascript associées qui permettront d'effectuer le rendu.


## controller.js
Le fichier `controller.js` fait le lien entre le modèle et la vue.
