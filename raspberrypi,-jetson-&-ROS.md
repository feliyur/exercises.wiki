## Flush and backup raspberry pi:

### Flush OS to SD Card:
```
sudo dd if=<input image>.img of=/dev/<SD card device> bs=1M
```

#### Backup

```
ssh pi "sudo dd if=/dev/mmcblk0 bs=1M | gzip -" | dd of=~/Desktop/pibackup.gz
```

to see progress, use either `pv` command (might need to install), or `dd ... status=progress` option. See [here](https://askubuntu.com/questions/215505/how-do-you-monitor-the-progress-of-dd).

## Reset Raspbian password

Instructions taken [from here](https://www.xfelix.com/2019/08/how-to-reset-raspbian-forgotten-password-if-you-still-have-ssh-login/).

Password is stored in `/etc/shadow` file. Removing user's `pi` password then running `sudo pi` will allow to change it without inputting the old one. 

more options [here](https://raspberrytips.com/forgot-raspberry-pi-password/)

## ROS 1

| | |
| --- | --- |
| `source /opt/ros/noetic/setup.bash` | or `<workspace_dir>/devel/setup.bash`. |
| `catkin build` | (prefer over `catkin make` which is the older version). |
| `catkin clean` | |
| `rostopic list` | |
| `rostopic echo TOPIC [-b bagfile] [-n num_messages]`| |  
| `rosbag record TOPIC1 [TOPIC2 TOPIC3 ...] -l<NUM> -O <output_name.bag>` | Record NUM messages on each topic. | 
| `rosrun rqt_reconfigure rqt_reconfigure` | Dynamic configure parameters. | 
| `export ROS_MASTER_URI=http://192.168.1.158:11311` | Set URI of roscore |


### Utils
| | |
| --- | --- |
| `catkin` | |
| `rostopic` | |
| `rosmsg` | |
| `rosbag` | |
| `rospack` | |
| `rviz` | |





### Installing ROS on Windows
http://wiki.ros.org/Installation/Windows

## Using Raspi camera

Enable camera via Preferences ==> Raspberry Pi Configuration ==> Interfaces ==> Camera

Take a single shot: 
```
raspistill -o test.jpg
```

Stream video
```
raspivid -o - -t 0 -w 800 -h 600 -fps 12  | cvlc -vvv stream:///dev/stdin --sout '#rtp{sdp=rtsp://:8091/}' :demux=h264
```

Source: [this tutorial](https://www.tomshardware.com/how-to/stream-live-video-raspberry-pi).

To reduce disconnects, can try to add `--rtsp-timeout 10 --h264-fps=12` arguments to `cvlc`. Make sure that `fps` argument to `raspivid` matches that of `cvlc`, i.e. number of frames produced matches the number consumed.



## Tricks

Correctly copy entire tree, e.g. rootfs
`cp -ax <src> <tgt>`

Kill all processes using a given port
`fuser -kv /dev/ttyUSB9`