# Installation and Setup

The first section describes how to install the hri api and its dependencies.
it is assumed that you are using [Ubuntu 14.04](http://releases.ubuntu.com/14.04/). 

***

# Contents
1. [Installation of ROS Indigo](https://github.com/uoa-robotics/nao_hri/wiki/installtion#1-installation-of-ros-indigo)

2. [Setting up a catkin workspace](https://github.com/uoa-robotics/nao_hri/wiki/installtion#2-setting-up-a-catkin-workspace)

3. [Installation of required open source libraries](https://github.com/uoa-robotics/nao_hri/wiki/installtion#3-installation-of-required-open-source-libraries)

4. [Installation of open source git repositories](https://github.com/uoa-robotics/nao_hri/wiki/installtion#4-installation-of-open-source-git-repositories)

5. [Installation of NAOqi](https://github.com/uoa-robotics/nao_hri/wiki/installtion#5-installation-of-naoqi)

6. [Configure ~/.bashrc](https://github.com/uoa-robotics/nao_hri/wiki/installtion#6-configure-bashrc)

7. [Build your workspace](https://github.com/uoa-robotics/nao_hri/wiki/installtion#7-build-your-workspace)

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
sudo apt-get install git ros-indigo-nao-robot python3-yaml sox libsox2 libsox-fmt-base libsox-fmt-alsa python-simplejson python-pip
```

Install nao robot meshes
```
sudo apt-get install ros-indigo-nao-meshes
```

```
pip install enum34
```

Python3 rospkg
```
sudo apt-get install python3-setuptools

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
user@pc:~$  rosinstall ~/catkin_ws/src http://rawgit.com/uoa-robotics/rosinstall_files/master/nao_catkin_ws.rosinstall

```
## 5. Installation of NAOqi
Extract the file ```pynaoqi-python-2.7-naoqi-1.14.5-linux64.tar.gz``` into your home directory and rename it naoqi_python

## 6. Configure ~/.bashrc
Open the file ~/.bashrc with the following command:

```bash
gedit ~/.bashrc
```

Delete the line (if it exists)

```bash
source /opt/ros/indigo/setup.bash
```

Add the following lines:

```bash
source ~/catkin_ws/devel/setup.bash
export PYTHONPATH=$PYTHONPATH:~/naoqi_python/
```

Make sure you open a new terminal instance, or run the following command in an existing terminal before you continue:

```bash
user@pc:~$ source ~/.bashrc
```

## 7. Build your workspace
Use the following commands to build the projects in your workspace:

```bash
user@pc:~$ cd ~/catkin_ws
user@pc:~$ catkin_make
```