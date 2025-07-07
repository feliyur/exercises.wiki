https://github.com/facebookresearch/habitat-lab

``` bash
docker run -it --name ubvnc --gpus all -p 5901:5901 -t -i fairembodied/habitat-challenge:testing_2022_habitat_base_docker 
```

https://github.com/NVIDIA/nvidia-docker/issues/341

https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html

https://github.com/facebookresearch/habitat-lab?tab=readme-ov-file#docker-setup


Get graphical access using VNC: http://blog.fx.lv/2017/08/running-gui-apps-in-docker-containers-using-vnc/

## Re-starting work
``` bash
docker start ubvnc && docker exec -it ubvnc /bin/bash
```