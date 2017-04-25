# Introduction

Le serveur apache gère 3 sites internet : 

+ Un [site](https://www.wt5.ephec-ti.be) qui présente l'entreprise. 
+ Un [site b2b](https://b2b.wt5.ephec-ti.be) pour la consultation et la vente des produits.
+ Un [intranet](https://intranet.wt5.ephec-ti.be) qui n'est accessible qu'aux employés de l'entreprise.

# Installation du serveur web

Nous avons décidé de travailler avec NGINX pour le web.

> [NGINX](https://hub.docker.com/r/_/nginx/)

On lance notre image docker avec cette commande ci-dessous. On ajoute comme paramètre le port 80 et 443 pour le web. On crée un volume pour avoir un lien entre l'image docker et notre dossier personnel : 

     docker run --name nginx -p 80:80 -p 443:443  -v /home/gregEphec/siteWeb:/usr/share/nginx/html:rw -d nginx

Ensuite on entre dans l'image docker avec la commande suivante : 

    docker exec -ti nginx bash


Si il y a eu des modifications il ne faut pas oublier de recharger la configuration en redémarrant NGINX.

    # Pour tester la configuration
    sudo nginx -t
    # Pour recharger la configuration
    sudo service nginx restart






