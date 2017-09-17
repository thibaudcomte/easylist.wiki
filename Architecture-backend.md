Le terme _backend_ réfère ici à l'interface et la logique de communication avec les sites marchands. Rappelons que nous n'avons besoin d'aucune infrastructure serveur. 

> Easylist ne fourni qu'un service de transfert de données entre recettes et sites marchands.

A cause de la nature potentiellement très changeante des _requirements_ du projet, le code se doit d'être très agile et adaptable au changement.

# Entités logiques

1. **Distributeur** - ou marchand - est un regroupement de **drives** sous une même enseigne ;
2. **Drive** est un emplacement physique proposant des **articles** ;
3. **Recette** est constituée d'une liste d'ingrédients et des instructions et possiblement des images et vidéos pas-à-pas ;
4. **Article** est un ingrédient (dans notre cas) ;
5. **Panier** est un ensemble d'**articles**.

# Workflow utilisateur et identification des composants logiciels

Nous avons besoin de : 
- localiser les drives ;
- gérer un profil utilisateur ;
- rechercher des recettes ;
- sélectionner des recettes ;
- rechercher les articles des drives du profil fournissant les ingrédients de recettes choisies ;
- gérer un panier avec des articles ;
- comparer les prix de paniers sur les drives du profil ;
- exporter un panier sur un site marchand ;
- rediriger l'utilisateur sur la page panier d'un site marchand.

# Service de localisation
