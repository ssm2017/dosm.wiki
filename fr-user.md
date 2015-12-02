# Comment accéder à mon interface de gestion ?
L'interface de gestion est disponible dans l'onglet "Simulateurs" de son profil utilisateur.

On clique sur le titre pour faire apparaitre la page du gestionnaire.

# Qu'est ce que le "type" ?
Dosm propose 3 niveaux d'utilisation : 
  * Machine
  * User
  * Simulator

Selon la configuration, on a acces à l'un ou l'autre des types.

## Niveau Machine
Sur un serveur physique il y a plusieurs comptes utilisateur qui ont chacun des simulateurs et ce mode permet d'accéder à tous les simulateurs sur la même page.
Ce mode propose : 
  * Une vue d'ensemble de tous les utilsateurs et simulateurs en un tableau
  * Toutes les options du niveau "User" pour chaque utilisateur de la machine.

## Niveau User
Ce mode permet d'accéder à tous les simulateurs d'un seul utilisateur de la machine.
Ce mode propose : 
  * Toutes les options du niveau "Simulator" pour chaque simulateur.
  * Gestion des OAR (sauvegarde du contenu d'une région)
  * Gestion des IAR (sauvegarde de l'inventaire d'un utilisateur)

## Niveau Simulator
Ce mode permet d'accéder seulement à un seul simulateur.
Ce mode propose : 
  * Démarrer le simulateur (si il est arreté)
  * Eteindre le simulateur (si on souhaite l'éteindre)
  * Killer le simulateur (si il ne réagit plus aux autres commandes)
  * Voir le journal de la console du simulateur
  * Voir la liste des régions avec leurs paramètres.
  * Envoyer des commandes à la console du simulateur (certaines commandes sont déjà prédéfinies)

# Que sont les managers ?
Les managers sont des utilisateurs qui ont le même acces au gestionnaire. Les managers sont listés en bas de la page du gestionnaire.

Par exemple, il peut tres bien y avoir un simulateur auquel ont acces plusieurs personnes pour effectuer les mêmes tâches de maintenance.

# Notes
## Temps de chargement et extinction d'un simulateur
Selon le contenu du simulateur, il prend plus ou moins de temps à démarrer et s'arreter surtout si il contient beaucoup de scripts et des assets de grande taille. (un simulateur vide prend quelques secondes pour démarrer mais un simulateur bien chargé peut prendre plusieurs minutes).

Donc quand vous utilisez les touches "Démarrer" ou "Eteindre", regardez dans le journal pour voir si il est bien arreté ou bien démarré avant d'appuyer de nouveau sur le bouton.

Un simulateur annonce "LOGINS ENABLED" quand il est prêt à recevoir un téléport.

## Bonnes pratiques
Il est recommandé de vérifier si une personne est présente sur le simulateur avant de le redémarrer. Pour cela, utiliser la commande "show users" puis regarder le journal afin de voir si quelqu'un est présent. Si c'est le cas, lui envoyer une alerte pour l'informer du redémarrage en lui donnant quelques minutes pour pouvoir se téléporter. (exemple : "alert la region va redemarrer dans 30 secondes") (note : OpenSimulator ne prend pas en compte les accents.)