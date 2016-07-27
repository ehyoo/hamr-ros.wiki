## Overview
This is the catkin workspace for the client-side HAMR software. It currently contains a single library- `hamr_interface`, which implements the communication protocol between some client and the HAMR.  

## Prerequisites for usage
1) Python 2.7  
2) ROS (this package was developed in Indigo, but later versions should work as well)  
3) Arduino IDE   

## Starting Instructions
1) Clone this repo (or just clone the package in this repo). 
as well as the [HAMR arduino repo](https://github.com/ehyoo/HAMR_embedded). 
2) Be sure the most recent code is flashed to the Arduino of the HAMR. It should already be flashed, but if you are not sure:  
-Clone the [HAMR arduino repo](https://github.com/ehyoo/HAMR_embedded) as well as the [required libraries to operate the HAMR](https://github.com/ehyoo/hamr-libraries).   
-Place the Arduino libraries into the `libraries` directory in your `Arduino` directory.  
-Flash the HAMR_embedded.ino code to the Arduino.  
3) 
## Pipeline
