# Introduction

Le serveur apache gère 3 sites internet : 

+ Un [site](http://www.wt5.ephec-ti.be) qui présente l'entreprise. 
+ Un [site b2b](http://b2b.wt5.ephec-ti.be) pour la consultation et la vente des produits.
+ Un [intranet](http://intranet.wt5.ephec-ti.be) qui n'est accessible qu'aux employés de l'entreprise.

# Installation du serveur web

Nous avons décidé de travailler avec NGINX pour le web.

> [NGINX](https://hub.docker.com/r/_/nginx/)

On lance notre image docker avec cette commande ci-dessous. On ajoute comme paramètre le port 80 et 443 pour le web. On crée un volume pour avoir un lien entre l'image docker et notre dossier personnel : 

     docker run --name nginx -p 80:80 -p 443:443  -v /home/gregEphec/siteWeb:/usr/share/nginx/html:rw -d nginx

Ensuite on entre dans l'image docker avec la commande suivante : 

    docker exec -ti nginx bash

On édite le fichier default.conf qui se trouve dans le dossier /etc/nginx/conf
On y ajoute ce qu'il nous faut pour nos 3 sites. Voici un exemple : 

    server {
            listen 80;
    
            root /usr/share/nginx/html/www;
            index index.html index.htm;
    
            server_name www.wt5.ephec-ti.be;
    
            location / {
                    try_files $uri $uri/ =404;
            }
    
    }

Nous avons choisi de créer notre propre page d'erreur 404 : 

    error_page  404              /custom_404.html;
    location = /custom_404.html {
        root usr/share/nginx/html;
        internal;
    }

Ainsi qu'une redirection quand nous essayons d’accéder au site via son adresse ip : 

    server_name  localhost;
    rewrite ^ http://www.wt5.ephec-ti.be? permanent;


Si il y a eu des modifications il ne faut pas oublier de recharger la configuration en redémarrant NGINX.

    - Pour tester la configuration
    > sudo nginx -t
    - Pour recharger la configuration
    > /etc/init.d/nginx reload



Mise en place du protocole HTTPS pour sécuriser nos pages : 

- Nous avons utilisé [Letsencrypt](https://letsencrypt.org/) pour utiliser des certificats gratuits

 * Installation de letsencrypt pour obtenir des certificats : `sudo apt-get install letsencrypt`
 * Monter un volume qui contiendra les certificats pour nginx : `-v /etc/letsencrypt:/etc/letsencrypt`
 * Stopper le container nginx : `docker stop moncontainernginx`
 * Récupérer les certificats avec le serveur dédié de letsencrypt : `sudo letsencrypt certonly --standalone --email mail@mail.com -d www.wt4.ephec-ti.be -d b2b.wt4.ephec-ti.be -d intranet.wt4.ephec-ti.be`
 * Compléter la config nginx
 


