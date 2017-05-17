# Introduction


Le service Owcloud est un service de partage de fichier mais à la différence des autres alternatives, le serveur où sont stocké vos fichers est sous votre contrôle.


# Installation

Pour lancer un countainer owncloud sous le port 8080:80 (-p 8080:80) et créer un volume (-v /home/fmdw/owncloud:/var/www/html) , nous avons utilisé la commande suivante: 

<i>sudo docker run --name=owncloud -d -p 8080:80 -v /home/fmdw/owncloud:/var/www/html owncloud:latest</i>

Il faut bien entendu préciser le port par lequel owncloud sera accéssible et où mettre sont ou ses volumes.

La commande suivante permet de renter dans le container en mode invite de commande

    sudo docker exec -ti owncloud bash 

# Configuration


