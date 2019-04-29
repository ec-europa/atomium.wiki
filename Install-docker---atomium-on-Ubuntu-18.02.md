## Install docker-ce

Follow the steps on https://linuxize.com/post/how-to-install-and-use-docker-on-ubuntu-18-04/

```
sudo apt update
sudo apt upgrade
sudo apt install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt update
sudo apt install docker-ce
sudo systemctl status docker
```

> ```
> ● docker.service - Docker Application Container Engine
>    Loaded: loaded (/lib/systemd/system/docker.service; enabled; vendor preset: enabled)
>    Active: active (running) since Mon 2019-04-29 16:17:27 CEST; 20s ago
>      Docs: https://docs.docker.com
>  Main PID: 12366 (dockerd)
>     Tasks: 16
>    CGroup: /system.slice/docker.service
>            └─12366 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
> ```

Some warnings might occur:

> ```
> level=warning msg="Your kernel does not support swap memory limit"
> level=warning msg="Your kernel does not support cgroup rt period"
> level=warning msg="Your kernel does not support cgroup rt runtime"
> ```

## Install pip3 + docker-compose

See https://stackoverflow.com/questions/49839028/how-to-upgrade-docker-compose-to-latest-version
```
sudo apt install python3-pip
pip3 install docker-compose
docker-compose -v
```
The output will look as if docker-compose was not installed.
Fear not! You only need to logout from the system, and login again, so that docker-compose is added to the path!

```
docker-compose-v
```
> docker-compose version 1.24.0, build 0aa5906


## Install atomium

    cd /path/to/my/php/projects
    git clone git@github.com:ec-europa/atomium.git
    cd atomium
    git checkout 7.x-2.x

From here on these are just the commands mentioned in Atomium's README.md.

    docker-compose up

or this to run in background:

    docker-compose up -d

Download dependencies and install Drupal:

    docker-compose exec web composer install
    docker-compose exec web ./vendor/bin/run drupal:site-install

    