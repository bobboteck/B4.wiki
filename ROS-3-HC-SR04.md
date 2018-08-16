To make a test with example code of [ROS-3-HC-SR04](https://github.com/bobboteck/B4/blob/master/experiments/ROS-3-HC-SR04/ROS-3-HC-SR04.ino) the first thing to do isola program Arduino Nano with this code.
After connect the Arduino with a USB cable at PINE64, and run the follow command to check which serial port is used (the USB is used ad virtual serial port).

`$ ll /dev/ttyUSB*`

The response ha like this:

`crw-rw---- 1 root dialout 188, 0 Feb 11  2016 /dev/ttyUSB0`

How you can see, current user not have a right permission to use this port, use this command to do the permission:

`$ sudo chmod 666 /dev/ttyUSB0`

You asked for root password, write them:

`[sudo] password for YOURUSER:`

Rewrite command to list device permission:

`$ ll /dev/ttyUSB*`

Now you can show, that current user have the right permission:

`crw-rw-rw- 1 root dialout 188, 0 Feb 11  2016 /dev/ttyUSB0`

After run roscore:

`$ roscore`

Open another shell 

`$ rosrun rosserial_python serial_node.py /dev/ttyUSB0`

and after run to show data in console:

`rostopic echo SonarOneRange_topic`

