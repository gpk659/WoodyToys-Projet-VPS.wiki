Image : 
    [fail2ban](https://hub.docker.com/r/superitman/fail2ban/)

Run it : 

    docker run -d -it \
    -v /var/log:/var/log \
    --name fail2ban \
    --net host \
    --privileged \
    superitman/fail2ban:latest