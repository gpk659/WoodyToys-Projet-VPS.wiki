# Installation

⚠️ Installation de fail2ban pour proteger son vps des attaques !

    apt-get update
    apt-get install fail2ban

Pour plus de facilité nous avons montés les logs asterisks dans un volume.
Ensuite on crée une règle dans fail2ban et on crée un fichier asterisk.conf dans le dossier /etc/fail2ban/actions.d

    [Definition]
 
    actionstart =
 
    actionstop =
 
    actioncheck = iptables -n -L FORWARD | grep -q 'DOCKER[ \t]'
 
    actionban = iptables -I DOCKER 1 -s <ip> -j DROP
 
    actionunban = iptables -D DOCKER -s <ip> -j DROP


Ensuite dans le dossier jail.d un autre fichier asterisk.conf

    [asterisk-docker]
    enabled  = true
    filter   = asterisk
    action   = docker-action[name=asterisk, protocol=all]
    logpath  = /var/log/asterisk/access.log 
    maxretry = 5
    bantime = 600

Pour l'installation d'un service VoIP, nous nous sommes tournés vers [Asterisk](https://hub.docker.com/r/dougbtv/asterisk/).

Nous récuperons l'image via cette commande : 

    docker pull dougbtv/asterisk

# Run the main asterisk container.

    sudo docker run \
      --name asterisk \
      --net=host \
      -v /mnt/docker/asterisk/sounds:/var/lib/asterisk/sounds/en/ \
      -v /mnt/docker/asterisk/:/etc/asterisk \
      -v /var/log/asterisk:/var/log/asterisk/ \
      -d -t dougbtv/asterisk14
	

Les fichiers à modifier sont : 

* users.conf
* extensions.conf
* sip.conf
* iax.conf

# Ajout d'utilisateurs

Pour ajouter des utilisateurs, il faut ajouter les lignes suivantes au fichier sip.conf.

    [102]  ;Numéro de l'utilisateur
    secret=azerty   ;Mot de passe de l'utilisateur
    callerid="102 Test"     ;Nom de l'utilisateur, tel que vu par les autres utilisateurs
    context=default ;Groupe de l'utilisateur (voir plus bas)
    type=friend     ;L'utilisateur peut appeler et être appelé
    host=dynamic
    nat=yes
    mailbox=102    ;Remettre le numéro de l'utilisateur

# Ajout de groupes

Les contextes sont définis dans le fichier extensions.conf.

Les contextes sont définis entre [ et ]. Pensez à toujours inclure au moins le contexte default.