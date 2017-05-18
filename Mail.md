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




# Configuration mailserver 

> Configuration basée sur le [wiki](https://github.com/hardware/mailserver/wiki) du repos hardware/mailserver