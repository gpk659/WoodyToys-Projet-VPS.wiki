# Introduction

Le serveur apache gère 3 sites internet : 

+ Un [site](https://www.wt5.ephec-ti.be) qui présente l'entreprise. 
+ Un [site b2b](https://b2b.wt5.ephec-ti.be) pour la consultation et la vente des produits.
+ Un [intranet](https://intranet.wt5.ephec-ti.be) qui n'est accessible qu'aux employés de l'entreprise.

# Installation du serveur Apache

Nous avons décidé de travailler avec Apache pour le web.

> [tutum/apache-php](https://github.com/tutumcloud/apache-php)

On lance notre image docker avec cette commande ci-dessous. On ajoute comme paramètre le port 80 pour le web 

    docker run -d -p 80:80 tutum/apache-php

Ensuite on crée un volume pour avoir un lien entre l'image docker et notre dossier personnel

    sudo docker run -it --name=apache -p 80:80 -p 443:443  \
    --volume /home/gpk_ephec/apache/www:/var/www/ \
    tutum/apache-php

On test que notre serveur apache est bien créer 

    curl http://localhost




