# Bienvenue sur le wiki _Easylist_ !

__Avertissement__: Le contenu de ce wiki est sujet à changements fréquents.

Le but de ce projet est de créer une application mobile permettant a ses utilisateurs de naviguer une collection de recettes de cuisine, de choisir une ou des recette(s), comparer le prix des ingredients auprès de distributeurs/marchands en ligne de type "drive" et finalement exporter les ingredients necessaires a leur confection dans le panier du distributeur retenu.

Les grandes lignes du fonctionnement sont présentées ci-dessous.

## Étape 1 : Definition des "drives"

L'utilisateur de l'application renseigne les "drives" d'intérêts pour lui, i.e. ceux proches de chez lui ou sur son trajet maison-travail par exemple. Plusieurs styles de recherche peuvent être proposes :
1. par code postal
2. par marque de distributeur
3. par selection sur une carte "maps"

Une fois cette selection complete, les choix seront persistes. Plus tard, un menu permettra de modifier ce "profil".

> Prototype : Dans un premier temps, seul le filtrage par marque distributeur sera possible. De plus, seules deux marques de marchands seront proposées (certainement Intermarché et Leclerc).

## Étape 2 : Recherche de recette(s)

L'utilisateur de l'application navigue un catalogue de recettes par mot-clé ou appartenance a une catégorie : 
- entrée, plat, dessert
- sucré, salé
- vegan, sans gluten ...

Éventuellement les recettes pourront provenir d'une base déjà existante telle WeCook. A définir.

> Prototype : Dans un premier temps, nous ne fournirons que quelques recettes définies localement, e.g. dans un fichier JSON. Il n'y aura pas de recherche possible. Les recettes seront affichées dans une simple liste défilante.

## Étape 3 : Comparaison des prix

L'utilisateur de l'application determine la fin du choix des recettes. Ensuite, la liste des ingredients des recettes sélectionnées sera soumise a comparaison auprès des marchands retenus a l'étape 1.

> Prototype : aucune restriction.

## Étape 4 : Selection du marchand et export des ingredients

L'utilisateur de l'application sélectionne le drive, puis easylist exporte les ingredients dans le panier du marchand. On propose ensuite a l'utilisateur final de naviguer vers le site marchand afin de valider sa commande. Il quitte alors easylist et peut arranger son panier comme bon lui semble.

> Prototype : aucune restriction.

