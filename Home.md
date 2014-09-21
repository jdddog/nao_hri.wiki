# Programming Nao with the Human Robot Interaction API
This page describes how to get started programming your Nao robot with the Human Robot Interaction API (HRI API), it is assumed that you are using [Ubuntu 14.04](http://releases.ubuntu.com/14.04/). The first section describes how to install the hri api and its dependencies. The second section contains tutorials for using the HRI API with your Nao robot.

***

### Contents
1. Installation and Setup

    1.1. Installation of ROS Indigo

    1.2. Setting up a catkin workspace

    1.3. Installation of required open source libraries

    1.4. Installation of open source git repositories

    1.5. Installation of NAOqi and Choregraphe

    1.6. Installation of OpenNI and Nite

2. Tutorials

    2.1. Starting hri api and rviz

    2.2. Introduction to HRI API

    2.3. Programing Nao to speak, blink and gesture (Python)

    2.4. Querying the World for entities of particular types and attributes (Python)

    2.5. Making Nao gaze and gesture at particular entities (Python)

    2.6. Making Nao speak and gesture to people simultaneously (Python)


***

# 1. Installation and Setup

### 1.1. Installation of ROS Indigo
Follow [these](http://wiki.ros.org/indigo/Installation/Ubuntu) instructions to install ROS Indigo on Ubuntu 14.04.

### 1.2. Setting up a catkin workspace
Follow [these](http://wiki.ros.org/catkin/Tutorials/create_a_workspace) instructions to set up a catkin workspace. This is where you will clone git repositories later on the tutorial.

### 1.3. Installation of required open source libraries
Open a terminal (ctrl+alt+t) and install the following software:

Blender 2.71
```
sudo add-apt-repository ppa:irie/blender
sudo apt-get update
sudo apt-get install blender
```

Git, nao_robot ros library and yaml for Python 3
```
sudo apt-get install git ros-indigo-nao-robot python3-yaml
```

Python3 rospkg
```
wget http://python-distribute.org/distribute_setup.py
sudo python3 distribute_setup.py

git clone git://github.com/ros/rospkg.git
cd rospkg
sudo python3 setup.py install
```

Python3 catkin_pkg
```
git clone https://github.com/ros-infrastructure/catkin_pkg.git
cd catkin_pkg
sudo python3 setup.py install
```

sudo apt-get install freeglut3-dev
sudo apt-get install libv4l-dev
http://wiki.ros.org/catkin/Tutorials/using_rosbuild_with_catkin
rosws set ~/fuerte_workspace/sandbox
https://github.com/ph4m/SensorKinect/archive/unstable.zip

### 1.3. Installation of open source git repositories
Navigate to the src folder in your rosbuild workspace with the following command:
```
user@pc:~$ cd ~/rosbuild_ws/
user@pc:~$  rosinstall ~/rosbuild_ws/src https://rawgit.com/uoa-robotics/rosinstall_files/master/nao_rosbuild_ws.rosinstall

```


Navigate to the src folder in your catkin workspace with the following command:

```
user@pc:~$  cd ~/catkin_ws/src
user@pc:~$  rosinstall ~/catkin_ws/src https://rawgit.com/uoa-robotics/rosinstall_files/master/nao_catkin_ws.rosinstall
```





