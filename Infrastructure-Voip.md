Pour l'installation d'un service VoIP, nous nous sommes tournés vers Asterisk.

    docker pull jmar71n/freepbx

Je récupère l'image docker et je la lance avec cette commande. J'ouvre aussi le port 80 pour pouvoir accéder à l'interface web ([freePBX](https://www.freepbx.org/)) : 

    docker run --name freePBX -d -p 5060-5061:5060-5061 -p 8080:80/tcp -t jmar71n/freepbx
