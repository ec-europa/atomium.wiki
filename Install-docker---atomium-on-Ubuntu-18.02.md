See also https://linuxize.com/post/how-to-install-and-use-docker-on-ubuntu-18-04/

    docker-compose

> Command 'docker-compose' not found, but can be installed with:
>
> sudo snap install docker          # version 18.06.1-ce, or
> sudo apt  install docker-compose
>
> See 'snap info docker' for additional versions.

    sudo snap install docker

> [sudo] password for lemonhead: 
> docker 18.06.1-ce from Canonical✓ installed

    docker-compose --version

> docker-compose version 1.22.0, build unknown

    docker-machine start default

> Docker machine "default" does not exist. Use "docker-machine ls" to list machines. Use "docker-machine create" to add a new one.

    docker-machine ls

> NAME   ACTIVE   DRIVER   STATE   URL   SWARM   DOCKER   ERRORS

    docker-machine 


    cd /path/to/my/php/projects
    git clone git@github.com:ec-europa/atomium.git
    cd atomium
    git checkout 7.x-2.x
    docker-compose up
    