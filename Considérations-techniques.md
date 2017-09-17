# Considérations techniques

Le projet ne possédant pas de resources financières pour l'instant, nous devons faire à l'économie.
Pour cette raison, il a été convenu de ne pas déployer de code coté serveur, ni de base de données.
Tous les traitements se feront au niveau du client. Un serveur basique sera mis en place pour servir les pages html, styles css, images et scripts javascript. Ainsi nous n'aurons virtuellement aucun frais d'infrastructure.

## Choix des Frameworks

Le travail se fera en parallèle: _backend _et _frontend_. Chacune s'exécutera cote client.

La technologie retenue pour la partie _backend_ : [TypeScript](http://www.typescriptlang.org/index.html).
La technologie retenue pour la partie _frontend _: [VueJS](https://vuejs.org/) ou [React](https://facebook.github.io/react/).

Ces solutions ont été retenues car bien documentées, supportées par la communauté de devs, et élégantes.

## Conventions de codage

Voir celles de TypeScript : [TS](https://github.com/Microsoft/TypeScript/wiki/Coding-guidelines).

## Environnements cibles

Easylist doit executer correctement partout, sur appareils mobiles et ordinateurs de bureau.
