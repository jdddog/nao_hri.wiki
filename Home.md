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

```bash
user@pc:~$ roscore
... logging to /home/user/.ros/log/3a034616-42a2-11e4-969d-50e5494cc771/roslaunch-user-pc-2730.log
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

```bash
user@pc:~$ roslaunch nao_hri nao_interaction.launch
... logging to /home/user/.ros/log/d29dcda4-42ae-11e4-b129-b8ca3a81a1e4/roslaunch-user-pc-12377.log
Checking log directory for disk usage. This may take awhile.
Press Ctrl-C to interrupt
Done checking log file disk usage. Usage is <1GB.

SUMMARY
========

PARAMETERS
 * /armature_name: Armature
 * /blender_target_controllers: /home/user/catki...
 * /launch_blender/blend_file: /home/user/catki...
 * /launch_blender/python_script: /home/user/catki...
 * /launch_blender/use_game_engine: False
 * /nao_gaze_action_server/action_server_name: gaze
 * /nao_gaze_action_server/axes: yz
 * /nao_gaze_action_server/controller_name: nao_gaze_controller
 * /nao_gaze_action_server/end_effector_frame: gaze
 * /nao_gaze_action_server/success_distance: 0.15
 * /nao_gaze_action_server/target_name: gaze_target
 * /nao_point_left_server/action_server_name: nao_point_left
 * /nao_point_left_server/axes: yz
...
```

## 1.2. Making Nao speak (Python)
Now that the background services have been started, lets learn how to make Nao speak.

### 1.2.1 The Code
This is an example script that makes Nao speak. You can also find it in the nao_hri package under: nao_hri/scripts/hri_say_examples.py

```python
1 #!/usr/bin/env python
2 # license removed for brevity
3 from nao_hri import Nao
4  
5 robot = Nao()
6 robot.say_and_wait("Hello")
7 robot.say_and_wait("I'm a crazy robot")
```

### 1.2.2 The Code Explained
Now, let's break the code down.

```python
1 #!/usr/bin/env python
```
Every hri_api script must have this declaration at the top. The first line makes sure your script is executed as a Python script.

```python
3 from nao_hri import Nao
```
The nao_hri import is so that we can use the Nao robot class to program Nao. 

```python
5 robot = Nao()
```
This line defines a Nao robot instance.

```python
6 robot.say_and_wait("Hello")
7 robot.say_and_wait("I'm a crazy robot")
```
This section of code makes Nao say "Hello" and then "I'm a crazy robot". The function robot.say_and_wait(text) instructs the robot to speak the text contained in the parameter text. This function returns when the robot has finished speaking.

## 1.3. Making Nao gesture (Python)
Now that we've made Nao speak, lets learn to make him gesture.

### 1.3.1 The Code
This is an example script that makes Nao gesture. You can also find it in the nao_hri package under: nao_hri/scripts/hri_gesture_examples.py

```python
 1 #!/usr/bin/env python
 2 # license removed for brevity
 3 from nao_hri import Nao, Gesture
 4 
 5 robot = Nao()
 6 robot.gesture_and_wait(Gesture.HandsOnHips)
 7 robot.gesture_and_wait(Gesture.MotionLeft)
 8 robot.gesture_and_wait(Gesture.MotionRight)
 9 robot.gesture_and_wait(Gesture.WaveLarm, duration=10.0)
10 robot.gesture_and_wait(Gesture.LarmDown)
11 robot.gesture_and_wait(Gesture.RarmDown)
```
