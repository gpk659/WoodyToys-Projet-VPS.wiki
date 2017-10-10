# Page qui regroupe toutes les commandes utiles concernant docker et linux.

#### Supprimer les containers "exited"

    sudo docker ps -a | grep Exit | cut -d ' ' -f 1 | xargs sudo docker rm

#### Stopper un container

    docker stop 'id'
#### Supprimer un container

    docker rm 'nom de l'image'

#### Supprimer une image docker

    docker rmi 'id'


#### Entrer dans une image 

    docker exec -ti 'nom_image' bash

## Utilisation de git pour uploader les fichiers de configuration
[:information_source:](https://delicious-insights.com/fr/articles/30-options-git-qui-gagnent-a-etre-connues/)
### Toutes les commandes pour git :

#### Afficher les modifications effectuées sur les fichiers
    
    git diff

#### Affiche l'état

    git status

#### Cloner un dépôt existant 

    git clone [url]

#### Synchroniser le modifications

    git pull

#### Placer des nouveaux fichiers

    git add

#### Valider les modifications

    git commit -m "votre_description"

#### Envoyer les nouveaux fichiers sur le repos github

    git push 


### Installer nano

    apt-get upgrade
    apt-get install nano
    export TERM=xterm