# Page qui regroupe toutes les commandes utiles concerant docker et linux.

#### Supprimer les containers exited

    sudo docker ps -a | grep Exit | cut -d ' ' -f 1 | xargs sudo docker rm

### Stopper un container

    docker stop 'id'
### Supprimer un container

    docker rm 'nom de l'image'

### Supprimer une image docker

    docker rmi 'id'

### Entrer dans une image 

    docker exec -ti 'nom_image' bash
