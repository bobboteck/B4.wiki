This example [ROS-3-HC-SR04](https://github.com/bobboteck/B4/blob/master/experiments/ROS-3-HC-SR04/ROS-3-HC-SR04.ino) send sonars informations ad ROS TOPIC.
## Programming and configure Arduino Nano
To make a test with example code of  the first thing to do is program Arduino Nano with this code.
After connect the Arduino with a USB cable at PINE64, and run the follow command to check which serial port is used (the USB is used as virtual serial port).

`$ ll /dev/ttyUSB*`

The response is like this:

`crw-rw---- 1 root dialout 188, 0 Feb 11  2016 /dev/ttyUSB0`

How you can see, current user not have a right permission to use this port, use this command to do the permission:

`$ sudo chmod 666 /dev/ttyUSB0`

You asked for root password, write them:

`[sudo] password for YOURUSER:`

Rewrite command to list device permission:

`$ ll /dev/ttyUSB*`

Now you can show, that current user have the right permission:

`crw-rw-rw- 1 root dialout 188, 0 Feb 11  2016 /dev/ttyUSB0`
## Start a test with ROS
Now we are ready to test the example with ROS, first open a terminal and run roscore:

`$ roscore`

Open another terminal to run rosserial on ttyUSB0:

`$ rosrun rosserial_python serial_node.py /dev/ttyUSB0`

To show the data open another  console and run the follow command to show the data of topic:

`rostopic echo SonarOneRange_topic`

The output example la show in picture below:

![SonarOneRange_topic](https://github.com/bobboteck/B4/blob/master/experiments/ROS-3-HC-SR04/rostopic-echo-SonarOneRange_topic.PNG)