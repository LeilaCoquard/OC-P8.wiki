# Introduction
Voici un document qui permet d'analyser la performance de notre site en vue de l'améliorer.
Nous allons tout d'abord auditer la performance du site [todolistme](http://todolistme.net/), puis le comparer à notre site et enfin nous en tirerons les conclusions afin d'améliorer et de développer notre site.

# Outil utilisé
Nous utilisons ici le DevTools "Lighthouse" de Chrome. 

![lighthouse](https://user-images.githubusercontent.com/45423105/87043445-4fe86500-c1f5-11ea-9296-1b88d6ebf64c.png)

Dans cette outil d'analyse, on trouve 4 parties :
- Performance
- Accessibility
- Best practices
- SEO
(+ Progressive web app, actuellement en développement)

A l'issue de l'analyse, chacune de ces parties obtient un score :
- 0 to 49 (rouge): Mauvais
- 50 to 89 (orange): Besoin d'amélioration
- 90 to 100 (vert): Bon

A noter que cette audit a été effectué avec la version Lighthouse 5.7.1. La version 6.0.0 est accessible [ici](https://developers.google.com/speed/pagespeed/insights/), elle peut donner des notations très différentes et marche seulement pour des sites en ligne.

# Audit du site todolistme

Le site todolistme.net a plus de fonctionnalités que notre site. Il est possible de : 
- Faire plusieurs todolist,
- Enregistrer une tâche à faire "Demain" ou "Plus tard",
- Trier les taches selon leur date de création, de manière alphabétique, aléatoire, afficher le top 3,
- Imprimer la todolist.

## Audit Desktop

Après avoir cliquer sur "générer un rapport" dans l'outil de performance Lighthouse, nous obtenons les résultats suivants.
![results-performance-todolistme](https://user-images.githubusercontent.com/45423105/87044986-95a62d00-c1f7-11ea-990f-a09d1e53989a.png)

### Performance
La performance de ce site est indiqué comme mauvais (36/100).

Le contenu principal de la page est visible rapidement (1.5s).

Mais les points suivants sont à améliorer :
- La vitesse d'affichage des contenus de la page (7.7s)
- Le délai à partir duquel la page commencera à être interactive (12.6s)
- Le délai à partir duquel la page sera pleinement interactive (13.5s)

Améliorations :
- Le format d'image comme JPEG 2000, JPEG XR, and WebP devrait être utilisée plutôt que PNG or JPEG, pour un téléchargement d'image plus rapide (meilleur compression), notamment sur le background.
- Il est conseillé de minifier les fichiers javascript (jQuery). En effet, seulement 27% de la librairie JQuery est utilisé.

### Accessibilité
L'accessibilité de ce site est indiqué comme mauvais (38/100).
- Les couleurs du background et du foreground n'ont pas un contraste suffisamment important.
- Les attribues Id devrait être unique.
- il est préférable d'utiliser des "alt" dans les balises images et des labels dans les formulaires.
- il n'y a pas de language indiqué dans le html.

### Bonnes pratiques
Les bonnes pratiques sont notées 57/100, donc devraient être améliorées :
- utiliser https au lieu de http, permet une meilleure sécurité.
- utiliser des écouteurs d'évènements passifs.

### SEO
Le SEO est noté 78/100, donc devrait aussi être amélioré :
- Ajouter un `<meta name="viewport">`

En terme de Progressive web app, le chargement se fait trop lentement et l'interaction se fait après plus de 10s.

## Audit Mobile

Les notations sur mobile sont similaires.

![mobile-audit](https://user-images.githubusercontent.com/45423105/87047494-e10e0a80-c1fa-11ea-9688-8d723cbe49b3.png)

## Conclusion
Cette application est lente et demanderait à être optimisée sur plusieurs point. L'expérience utilisateur pourrait aussi être améliorées (on met du temps à comprendre comment ajouter une todolist et où sont les todolist enregistrées.)

# Comparaison avec notre site

## Audit avant et après améliorations
Cet outil d'analyse m'a permis d'améliorer les performances du site sur plusieurs points.

Voici les résultats de l'audit avant modifications :

![audit-before](https://user-images.githubusercontent.com/45423105/87049924-d608a980-c1fd-11ea-9f9b-c5589259f0cc.png)

A la suite de cet audit, j'ai effectué des modifications telles que :
- Ajout `aria-label="new-todo"` dans l'input `new-todo` du html
- Ajout `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
- Ajout `<meta name="Description" content="It is a todolist app that help to manage our tasks">`

Les résultats après modifications sont nettement améliorés :

![audit-after](https://user-images.githubusercontent.com/45423105/87642685-2033e280-c74a-11ea-86c3-9eb5fcb0da96.png)

Il nous reste quelques améliorations à faire comme minifier les fichiers css et javascript.

## Comparaison des 2 sites

Notre site a beaucoup moins de fonctionnalités que le site todolistme. En vue d'un éventuel développement de notre application, nous pouvons noter les points d'attention suivants :
- L'application todolistme étant assez lente au chargement, il est important pour notre application de garder un temps de chargement le plus optimisé possible, notamment en éviter des fichiers trop lourds et inutiles.
- Réfléchir sur l'utilité des libraries / framework utilisés. Ils peuvent alourdir le code pour une application très simple, mais peuvent être très utiles pour des applications plus complexes.
- Garder un site responsive et mobile-first, surtout pour ce type d'application, pouvant être très utile au quotidien sur mobile.
- Utiliser un transpileur comme Babel pour écrire le javascript en ES6/7 et pouvoir utiliser des nouvelles fonctionnalités.