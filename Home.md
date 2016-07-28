## Overview
This is the catkin workspace for the client-side HAMR software. It currently contains a single library, `hamr_interface`, which implements the communication protocol between some client and the HAMR.  

## Prerequisites for usage
1) Python 2.7  
2) ROS (this package was developed in Indigo, but later versions should work as well)  
3) Arduino IDE   

## Starting Instructions
1) Clone this repo (or just clone the package in this repo).  
2) Be sure the most recent code is flashed to the Arduino of the HAMR. It should already be flashed, but if you are not sure:  
  -Clone the [HAMR arduino repo](https://github.com/ehyoo/HAMR_embedded) as well as the [required libraries to operate the HAMR](https://github.com/ehyoo/hamr-libraries).   
  -Place the Arduino libraries into the `libraries` directory in your `Arduino` directory.  
  -Flash the HAMR_embedded.ino code to the Arduino via the Arduino IDE after ROS Arduino library generation seen in step 4.  
3) Place the `hamr_interface` library into your catkin workspace and `catkin_make`.  
4) Generate the ROS Arduino libraries using the command `rosrun rosserial_arduino make_libraries.py [path to your Arduino Library directory]`   
5) Initialize the Arduino as a ROS node through `roslaunch hamr_interface hamr_setup.launch`  
6) Run other ROS files to communicate with the node.  

## Pipeline  
To describe the current communication process, let us take for example the `joystick_controller` example. Once the Arduino is initialized and the `joystick_controller` is run, there are two nodes and two topics. The nodes are:  
1) `joystick_controller`  
2) `hamr`  
and the topics are:  
1) `/hamr_command`  
2) `/hamr_state`  
The `joystick_controller` is a ROS node that is a subclass of the class `hamr_controller`, which provides a useful abstraction for sending commands to the HAMR. All other ROS nodes that communicate with the HAMR should be a subclass of `hamr_controller`. `hamr` is the node representation of the HAMR. The `hamr` node continuously sends a stream of `hamr_state.msg` through the `/hamr_state` topic. When a button is pressed on the joystick, a message is sent through `/hamr_command`. 