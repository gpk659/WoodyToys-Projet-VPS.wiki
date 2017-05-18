# Introduction

Nous avons travaillé avec l'image suivante : 

> [hardware/mailserver](https://hub.docker.com/r/hardware/mailserver/)
***


> Github [hardware/mailserver](https://github.com/hardware/mailserver)

### :bulb: L'image de hardware/mailserver tourne avec d'autres images pour permettre un service complet :

-  <bold>postfixadmin</bold> : pour avoir une administration simplifiée via une interface web.
- ### rainloop : interface web pour consulter ses mails.
- ### nginx : serveur web pour gérer postfixadmin et rainloop.
- ### mariadb : base de données contenant les mots de passes des users pour PostfixAdmin