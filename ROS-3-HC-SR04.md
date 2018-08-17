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

![rosserial_python](https://github.com/bobboteck/B4/blob/master/experiments/ROS-3-HC-SR04/rosrun-rossserial_python.PNG)

To show the data open another  console and run the follow command to show the data of topic:

`rostopic echo SonarOneRange_topic`

The output example la show in picture below:

![SonarOneRange_topic](https://github.com/bobboteck/B4/blob/master/experiments/ROS-3-HC-SR04/rostopic-echo-SonarOneRange_topic.PNG)

## Use rqt_plot with topic
Because all the GUI tool require a lot fo CPU (and GPU) power, I use a Virtual Machine (in this case an Hyper-V VM on Windows 10), of course on the VM is installed Ubuntu 16.04 and ROS Kinetic.
With PINE64 switched on and running **roscore**, open a new terminal in the VM and run this command:

`export ROS_MASTER_URI=http://pine64:11311/`

The command **export** is used to reference a remote **roscore**, with the parameter **ROS_MASTER_URI**, that you can find in the terminal you have running **roscore** on the PINE64.

![ROS_MASTER_URI](https://github.com/bobboteck/B4/blob/master/experiments/ROS-3-HC-SR04/roscore-ros_master_uri.PNG)

If you have restarted a PINE64, afther the previous example, you need to resrtart rosserial:

`rosrun rosserial_python serial_node.py /dev/ttyUSB0`

Now you can run **rqt_plot** to show grafic data of sensor: 

`rqt_plot SonarOneRange_topic`

In the picture below the graph of sensor.

![rqt_plot](https://github.com/bobboteck/B4/blob/master/experiments/ROS-3-HC-SR04/rostopic-SonarOneRange-rqt_plot.PNG)
