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


# Cleaml

Setting up a server (using docker): https://clear.ml/docs/latest/docs/deploying_clearml/clearml_server_linux_mac + bringing it up

