# Programming Nao with the Human Robot Interaction API
This page describes how to get started programming your Nao robot with the Human Robot Interaction API (HRI API).

***

### Contents

1. Tutorials

    1.1. Starting hri_api

    1.2. Programing Nao to speak, gaze and gesture (Python)

    1.3. Making Nao speak, gaze and gesture at people simultaneously (Python)
   
    1.4. Querying the World for objects Nao can sense (Python)

    1.5. Listening to what people say (Python)

***
# 1. Tutorials
These tutorials describe how to get started programming human-robot interaction for the Nao humanoid robot. Make sure that Nao is on, connected to the network and in a stable standing pose. All of the examples described in this tutorial are located in the folder nao_hri/scripts.

## 1.1. Starting hri api
A number of background services need to be started before you can run your human-robot interaction programs on Nao. First, open a terminal terminal window and start the ros master service:

```
user@pc:~$ roscore
... logging to /home/jamie/.ros/log/3a034616-42a2-11e4-969d-50e5494cc771/roslaunch-pc-2730.log
Checking log directory for disk usage. This may take awhile.
Press Ctrl-C to interrupt
Done checking log file disk usage. Usage is <1GB.

started roslaunch server http://pc:54570/
ros_comm version 1.11.9


SUMMARY
========

PARAMETERS
 * /rosdistro: indigo
 * /rosversion: 1.11.9

NODES

auto-starting new master
process[master]: started with pid [2742]
ROS_MASTER_URI=http://pc:11311/

setting /run_id to 3a034616-42a2-11e4-969d-50e5494cc771
process[rosout-1]: started with pid [2755]
started core service [/rosout]
```

Then, in a new terminal tab, start the hri_api background services:

```
user@pc:~$ roslaunch nao_hri nao_interaction.launch
```

## 1.2. Making Nao speak (Python)
In this section we learn how to make Nao speak.

### 1.2.1 The Code
This is an example script that makes Nao speak. You can also find it in the nao_hri package (nao_hri/scripts/hri_say_examples.py).

```python
1  from nao_hri import Nao
2  
3  robot = Nao()
4  robot.say_and_wait("Hello")
5  robot.say_and_wait("I'm a crazy robot")
```

### 1.2.2 The Code Explained

```python
1  from nao_hri import Nao
```