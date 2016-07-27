## Overview
This is the catkin workspace for the client-side HAMR software. It currently contains a single library- `hamr_interface`, which implements the communication protocol between some client and the HAMR.  

## Prerequisites for usage
1) Python 2.7  
2) ROS (this package was developed in Indigo, but later versions should work as well)  
3) Arduino IDE   

## Starting Instructions
1) Clone this repo (or just clone the package in this repo).  
2) Be sure the most recent code is flashed to the Arduino of the HAMR. It should already be flashed, but if you are not sure:  
  -Clone the [HAMR arduino repo](https://github.com/ehyoo/HAMR_embedded) as well as the [required libraries to operate the HAMR](https://github.com/ehyoo/hamr-libraries).   
  -Place the Arduino libraries into the `libraries` directory in your `Arduino` directory.  
  -Flash the HAMR_embedded.ino code to the Arduino via the Arduino IDE.  
3) Place the `hamr_interface` library into your catkin workspace and `catkin_make`. 
4) Run! You can use the test interface or, if you have a controller, the joystick interface.

## Pipeline  
The main 