# Docker

|                        |                 |
| ---------------------- | --------------- |
| docker run hello-world | sanity check    |
| docker ps              | list containers |


## Run without sudo:
https://askubuntu.com/questions/477551/how-can-i-use-docker-without-sudo


``` bash
# Add the docker group if it doesn't already exist:
sudo groupadd docker

# Add the connected user "$USER" to the docker group. Change the user name to match
# your preferred user if you do not want to use your current user:
sudo gpasswd -a $USER docker
```

Either do a `newgrp docker` or log out/in to activate the changes to groups.

``` bash

docker run hello-world
```
to check if can run docker without sudo.

## nvidia container toolkit
Taken from [here](https://saturncloud.io/blog/how-to-install-pytorch-on-the-gpu-with-docker/).

``` bash
$ distribution=$(. /etc/os-release;echo  $ID$VERSION_ID)  

# NOTE: apt-key is deprecated and will produce a warning as of Ubuntu 22.04. Will need to modify this to use gpg command instead
$ curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -  
$ curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list
```



# Cleaml

Setting up a server (using docker): https://clear.ml/docs/latest/docs/deploying_clearml/clearml_server_linux_mac + bringing it up. 

Server starts on http://localhost:8080. Go to the profile page (right top button or http://localhost:8080/profile) ==> add credentials ==> copy as input into `clearml-init` (below).

Locally: 
```
pip install clearml
clearml-init
```


