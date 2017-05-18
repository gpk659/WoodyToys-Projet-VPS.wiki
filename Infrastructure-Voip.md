# Installation

Pour l'installation d'un service VoIP, nous nous sommes tournés vers Asterisk.

Nous récuperons l'image via cette commande : 

    docker pull dougbtv/asterisk

# Run the main asterisk container.
    docker run \
        --name asterisk \
        --net=host \
        -d -t dougbtv/asterisk

Les fichiers à modifier sont : 

* users.conf
* extensions.conf
* sip.conf
* iax.conf