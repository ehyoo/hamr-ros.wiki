The `hamr_controller` class provides an interface to send messages to the HAMR.
### Holonomic Control
####`send_x(self, value=0.0)`  
Send the HAMR in the x direction at some `value` speed.  
####`send_y(self, value=0.0)`  
Send the HAMR in the y direction at some `value` speed.
####`send_r(self, value=0.0)`  
Rotate the HAMR turret at some `value` speed. The HAMR rotates positively in the counterclockwise direction.  
### PID Control
#### `send_pid(self, drive_side, p=0.0, i=0.0, d=0.0)`
Adjusts the motor PID. `drive_side` accepts `left`, `right`, and `turret`. Adjustments are not permanent- to make permanent changes to the PID changing the embedded code is necessary.
####`send_holo_pid(self, drive_type, p=0.0, i=0.0, d=0.0)`
Adjusts holonomic PID.`drive_type` accepts `x`, `y`, or `r`. Adjustments are not permanent- to make permanent changes to the PID changing the embedded code is necessary.
### Miscellaneous
####`send_dif_drive(self, drive_type, value=0.0)`
Sends a differential drive command to the HAMR. `drive_type` accepts `v` or `r`, `v` for base control and `r` for turret control. NOTE: In order for differential drive to work, the embedded code must be changed.
####`kill_motors(self)`
Resets all motor drive commands to 0. There is no guarantee that the motors will be killed in every circumstance. 

