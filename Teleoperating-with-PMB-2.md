
**PMB-2** can be teleoperated with these ways:
1. **Joystick**
2. *Keyboard*
3. *Send commands directly '/mobile_base_controller/cmd_vel'*

# Joystick

To teleoperate PMB-2 with joystick you should: 
1. Power up PMB-2
2. Wait till PMB-2 activates
3. Plug-in joystick USB cable to the PMB-2 USB slot.
4. Activate the joystick commands by pressing the 'X' button, and drive using the controllers.
![Image](http://wiki.ros.org/Robots/PMB-2?action=AttachFile&do=get&target=logitech-joystick.png)

# Keyboard

>This way for more advanced user and have been tested only in simulation.< 
To teleoperate PMB-2 with keyboard you should:
1. Use installation [guide](http://wiki.ros.org/Robots/PMB-2/indigo_install) for PMB-2
2. Following command should be run in another terminal to control the robot with the keyboard arrow keys
'rosrun key_teleop key_teleop.py'

# Send commands directly

