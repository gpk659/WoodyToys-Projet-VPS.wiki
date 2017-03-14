# Introduction


Le service DNS (Domain Name Service) est un service TCP/IP permettant la correspondance entre un nom de domaine qualifié (FQDN : Fully Qualified Domain Name) et une adresse IP, par exemple www.wt5.ephec-ti.be =  151.80.119.132. Ainsi, grâce à DNS, il n'est pas nécessaire de se souvenir des adresses IP.

Ce guide est permet la configuration et la maintenance d'un serveur DNS BIND9 dans un container Docker.

# Installation

Pour ce projet, nous avons choisi l'image suivante :  
> [sameersbn/bind/](https://hub.docker.com/r/sameersbn/bind/)

Ce dockerfile crée un container DNS Bind9 et met en place une interface web via WebMin facilitant sa configuration.

On construit donc l'image de Bind disponibles sur Dockerhub. 

    sudo docker pull sameersbn/bind 

On lance ensuite la commande run afin de lancer le container. Dans les options de la commander run, il est nécéssaire d'ouvrir les ports nécessaires au fonctionnement de Bind, 53 tcp et udp, ainsi que le port 10000 pour la configuration via WebMin.

    docker run --name bind -d --restart=always \
     --publish 53:53/tcp --publish 53:53/udp --publish 10000:10000/tcp \
     --volume /srv/docker/bind:/data \
     sameersbn/bind:latest

La commande suivante permet de renter dans le container en mode invite de commande

    sudo docker exec -ti bind bash 

# Configuration

Nous avons décidés de configurer le DNS en ligne de commande et non avec l'interface Web.

En premier on edite le fichier named.conf.local pour y ajouter une zone et faire de BIND9 un serveur maître : 

    zone "wt5.ephec-ti.be"{ \
     type master; \
     file "/etc/bind/zones/db.wt5.ephec-ti.be"; \
    }; \




