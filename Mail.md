# Introduction

Nous avons travaillé avec l'image suivante : 

> [hardware/mailserver](https://hub.docker.com/r/hardware/mailserver/)
***


> Github [hardware/mailserver](https://github.com/hardware/mailserver)

### :bulb: L'image de hardware/mailserver tourne avec d'autres images pour permettre un service complet :

- **postfixadmin** : pour avoir une administration simplifiée via une interface web.
- **rainloop** : interface web pour consulter ses mails.
- **nginx** : serveur web pour gérer postfixadmin et rainloop.
- **mariadb** : base de données contenant les mots de passes des users pour PostfixAdmin

# Utilisation

#### 1. Obtenir la dernière version de l'image
    # Depuis hub.docker.com :
    docker pull hardware/mailserver

    # or build it manually :
    docker build -t hardware/mailserver https://github.com/hardware/mailserver.git

#### 2. Obtenir le derniere version du docker-compose.yml

> [docker-compose.yml](https://github.com/hardware/mailserver/blob/master/docker-compose.sample.yml)

##### :bulb: : Adapter les paramètres en fonction de votre configuration

#### 3. 


# Certificats https

    sudo docker run -it --rm -v /mnt/docker/nginx/certs:/etc/letsencrypt -p 80:80 -p 443:443 xataz/letsencrypt certonly --
    standalone --rsa-key-size 4096 --agree-tos -m contact@wt5.ephec-ti.be -d mail.wt5.ephec-ti.be -d webmail.wt5.ephec-
    ti.be -d postfixadmin.wt5.ephec-ti.be

# Configuration mailserver 

> Configuration basée sur le [wiki](https://github.com/hardware/mailserver/wiki) du repos hardware/mailserver