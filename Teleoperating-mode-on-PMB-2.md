
**PMB-2** can be teleoperated with these ways:
1. **Joystick**
2. *Keyboard*
3. *Send commands directly to '/mobile_base_controller/cmd_vel'*

# Joystick

For teleoperating PMB-2 with joystick you should: 
1. Power up PMB-2
2. Wait till PMB-2 activates
3. Plug-in joystick USB cable to the PMB-2 USB slot.
4. Activate the joystick commands by pressing the 'X' button, and drive using the controllers.
![Here the 'X'](https://image.ibb.co/bzeG4H/IMG_20180424_151308.png)

# Keyboard

>This way for more advanced user and have been tested only in simulation.

To teleoperate PMB-2 with keyboard you should:
1. Use installation [guide](http://wiki.ros.org/Robots/PMB-2/indigo_install) for PMB-2
2. Following command should be run in another terminal to control the robot with the keyboard arrow keys
>cd ~/pmb2_public_ws

>source ./devel/setup.bash

>rosrun key_teleop key_teleop.py

# Send commands directly

>This way for more advanced user and have been tested only in simulation.

If you need teleoperating PMB-2 through sending commands you can try this way:
1. Use installation [guide](http://wiki.ros.org/Robots/PMB-2/indigo_install) for PMB-2
2. Run simulation from the guide
3. Then open another terminal and insert these commands:
>cd ~/pmb2_public_ws

>source ./devel/setup.bash

and 
>rostopic pub /mobile_base_controller/cmd_vel geometry_msgs/Twist -r 3 -- '[0.5,0.0,0.0]' '[0.0, 0.0, 0.0]

for forward and backward moving. Change first arguments to make it move backward or forward.
-r 3 means that message will be published 3 times per second.
and 
>rostopic pub /mobile_base_controller/cmd_vel geometry_msgs/Twist -r 3 -- '[0.0,0.0,0.0]' '[0.0, 0.0, 0.3]

for rotating about itself. 0.3 means that this will make TIAGo rotate about itself leftwards at 0.3 rad/s. 

# References:
1. [ROS tutorial](http://wiki.ros.org/Robots/PMB-2)
2. [PMB-2 Manual](http://pal-robotics.com). Must be requested from the manufacturer.