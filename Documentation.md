The `hamr_controller` class provides an interface to send messages to the HAMR.
### Holonomic Control
####`send_x(self, value=0.0)`  
Send the HAMR in the x direction at some `value` speed.  
####`send_y(self, value=0.0)`  
Send the HAMR in the y direction at some `value` speed.
####`send_r(self, value=0.0)`  
Rotate the HAMR turret at some `value` speed. The HAMR rotates positively in the counterclockwise direction.  
#### `send_pid

