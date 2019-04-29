## Install docker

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

## Install atomium

    cd /path/to/my/php/projects
    git clone git@github.com:ec-europa/atomium.git
    cd atomium
    git checkout 7.x-2.x
    docker-compose up
    