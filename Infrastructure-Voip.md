Pour l'installation d'un service VoIP, nous nous sommes tournés vers Asterisk.

    docker pull jmar71n/freepbx

Lancement de l'image : 

    docker run --net=host -d -t jmar71n/freepbx