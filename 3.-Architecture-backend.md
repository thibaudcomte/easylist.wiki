Le terme _backend_ réfère ici à l'interface et la logique de communication avec les sites marchands. Rappelons que nous n'avons besoin d'aucune infrastructure serveur. 

> Easylist ne fourni qu'un service de transfert de données entre recettes et sites marchands.

A cause de la nature potentiellement très changeante des _requirements_ du projet, le code se doit d'être très agile et adaptable au changement.

# Entités logiques

1. **Distributeur** - ou marchand - est un regroupement de **drives** sous une même enseigne ;
2. **Drive** est un emplacement physique d'un **distributeur** proposant des **articles** ;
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

Il appartient à l'entité **distributeur** de présenter la liste de ses **drives**.
Le service de localisation devra donc avoir accès à la liste des **distributeurs** afin d'agréger la localisation des **drives** et permettre de filtrer selon un ou des critères de recherche.

# Service de gestion du profil utilisateur

Le profil sera persisté dans le _localStorage_ du navigateur web. Le stockage de l'information est permanente; on conserve les données suite à une fermeture du site _Easylist_ ; les données sont disponibles tant que l'utilisateur ne vide pas le cache de son navigateur.

> Dans un premier temps, le profil ne contiendra que les **drives** retenus par l'utilisateur.

# Service de gestion des recettes

Pour ce qui est de la recherche, ce sera à déterminer post-prototypage. Aussi, on étudiera la faisabilité de pouvoir modifier le nombre de convives et calculer les quantités des ingrédients de la recette en conséquence.

On maintient une liste des recettes retenues par l'utilisateur. Le stockage de l'information est temporaire ; on perd les données suite à une fermeture du site Easylist. On utilisera donc le _sessionStorage_ du navigateur.

# Service d'interrogation d'un drive

On veut pouvoir récupérer les articles nécessaires à la confection des recettes. En prenant soin de respecter les quantités.

# Service de soumission à un drive

On veut pouvoir ajouter les articles au panier du drive.

# Service de navigation sur un drive

Après l'ajout au panier, on permet à l'utilisateur de naviguer sur le drive afin de modifier et valider ses achats, puis payer (et certainement s'identifier). 
