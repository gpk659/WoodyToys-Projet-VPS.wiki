# Page qui regroupe toutes les commandes utiles concerant docker et linux.

#### Supprimer les containers exited

    sudo docker ps -a | grep Exit | cut -d ' ' -f 1 | xargs sudo docker rm

### Stopper un container

    docker stop 'id'

### Supprimer une image docker

    docker rm 'id'

