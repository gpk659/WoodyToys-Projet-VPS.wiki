# Introduction


> Le service nextcloud est un service de partage de fichier mais à la différence des autres alternatives, le serveur où sont stocké vos fichers est sous votre contrôle.


# Installation

Pour lancer un container owncloud sous le port 8080:80 (-p 8080:80) et créer un volume (-v /home/fmdw/owncloud:/var/www/html) , nous avons utilisé la commande suivante: 

    sudo docker run --name=owncloud -d -p 8080:80 -v /home/fmdw/owncloud:/var/www/html owncloud:latest

Il faut bien entendu préciser le port par lequel owncloud sera accessible et où mettre sont ou ses volumes.

La commande suivante permet de renter dans le container en mode invite de commande

    sudo docker exec -ti owncloud bash 

# Configuration

Il y a plusieurs manière pour configurer owncloud:
* Directement dans le container
* Dans le volume
* Via l'interface web (solution que nous avons choisie)

### 1. Il faut créer son compte administrateur
Pour cela il suffit de suivre les instructions affichée à l'écran.

### 2. Configurer le partage de fichier et autres services possible via le panel administration

### 3. Créer des utilisateurs (panel utilisateur)

Nous avons ici créer deux types d'utilisateurs : 
* les administrateur (admin) 
* et les utilisateurs "classique" (users). 
Ils n'ont bien entendu pas les mêmes permissions et capacités.

### 4. Gérer le partage des fichiers en fonction des droits de chaque utilisateurs (ou de chaque groupe)

Pour ce projet nous avons décidé de laisser tous les droits aux users sauf celui de supprimer des dossiers et/ou fichiers

# 4. Fonctionnalités supplémentaires

Nous avons ici prit la décision de rajouter un agenda sur le owncloud. Cet agenda est multiple, il est composé de celui pour les users et celui pour les admins. Bien sûr les admin peuvent également modifier et voir le calendrier users ce qui n'est pas le cas dans l'autres sens! 


