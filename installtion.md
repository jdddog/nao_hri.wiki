# Installation and Setup

The first section describes how to install the hri api and its dependencies.
it is assumed that you are using [Ubuntu 14.04](http://releases.ubuntu.com/14.04/). 

***

# Contents
1. Installation of ROS Indigo

2. Setting up a catkin workspace

3. Installation of required open source libraries

4. Installation of open source git repositories

5. Installation of NAOqi

6. Configure ~/.bashrc

7. Build your workspace

## 1. Installation of ROS Indigo
Follow [these](http://wiki.ros.org/indigo/Installation/Ubuntu) instructions to install ROS Indigo on Ubuntu 14.04.

## 2. Setting up a catkin workspace
Follow [these](http://wiki.ros.org/catkin/Tutorials/create_a_workspace) instructions to set up a catkin workspace. This is where you will clone git repositories later on the tutorial.

## 3. Installation of required open source libraries
Open a terminal (ctrl+alt+t) and install the following software:

Blender 2.71
```
sudo add-apt-repository ppa:irie/blender
sudo apt-get update
sudo apt-get install blender
```

Git, nao_robot ros library and yaml for Python 3
```
sudo apt-get install git python3-yaml  sudo apt-get install sox libsox2 libsox-fmt-base libsox-fmt-alsa python-simplejson python-pip
```

```
pip install enum34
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

## 4. Installation of open source git repositories
Navigate to the src folder in your catkin workspace with the following command:
```
user@pc:~$ cd ~/catkin_ws/
user@pc:~$  rosinstall ~/catkin_ws/src https://rawgit.com/uoa-robotics/rosinstall_files/master/nao_catkin_ws.rosinstall

```
## 5. Installation of NAOqi
Extract the file ```pynaoqi-python-2.7-naoqi-1.14.5-linux64.tar.gz``` into your home directory and rename it naoqi_python

## 6. Configure ~/.bashrc

```bash
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
echo "export PYTHONPATH=$PYTHONPATH:~/naoqi_python/" >> ~/.bashrc
source ~/.bashrc
```

## 7. Build your workspace
Use the following commands to build the projects in your workspace:

```bash
cd ~/catkin_ws
catkin_make
```