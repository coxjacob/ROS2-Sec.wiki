Installing ROS2

I used Ubuntu 18 to create a VM on VMware
Use instructions from https://github.com/ros2/ros2/wiki/Linux-Install-Debians to install bouncy on Ubuntu 18. This fails for Ubuntu 16 builds. So, Use Ubuntu 18. 

Install Ubuntu 18
Install ROS Bouncy

update .bashrc (located in home directory) by adding he following code snippets to the very end. 

* source /opt/ros/bouncy/share/ros2cli/environment/ros2-argcomplete.bash
* export ROS_DISTRO=bouncy
* source /opt/ros/bouncy/setup.bash
