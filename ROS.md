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
