In this experiment is used a **Range message** to send data form **Arduino** to **ROS**, and show it on _topic_, _rqt_plot_ and _rviz_ without and with B4's [URDF](https://github.com/bobboteck/B4/blob/master/b4-description/urdf/b4.urdf) model.

## The schema of circuit
![Schema of test circuit with HC-SR04](https://github.com/bobboteck/B4/blob/master/experiments/ROS-Range-HC-SR04/ROS-Range-HC-SR04-Schema.PNG)

## Look at the code
All Arduino code is [here](https://github.com/bobboteck/B4/blob/master/experiments/ROS-Range-HC-SR04/ROS-Range-HC-SR04.ino), but in this wiki page is reported a short description of the most important line.
The first is the include of Range.h file, where defined the properties of object that represents a [Range message](http://docs.ros.org/api/sensor_msgs/html/msg/Range.html).

```c++
#include <sensor_msgs/Range.h>
```

Now define de object of type _Range_ and the name of the _Topic_.

```c++
sensor_msgs::Range uSonarRangeMsg;
ros::Publisher pub_range("uSonarRange_topic", &uSonarRangeMsg);
```

In the _setup_ function is initialized the **ROS** _Node_ and setting the fixed properties of Range message object.
As you can see, the _radiation_type_ is set at ULTRASOUND, the _frame_id_ in this case have the same name of topic, but in the definitive version it will be changed. The value of _min_range_ and _max_range_ value of the measure that can be considered valid. The _field_of_view_ is the size of the arc that the distance reading is valid for [rad].

```c++
void setup() 
{
  // ROS InitNode
  nh.initNode();
  nh.advertise(pub_range);

  uSonarRangeMsg.radiation_type = sensor_msgs::Range::ULTRASOUND;
  uSonarRangeMsg.header.frame_id = frameid;  // frameid is "uSonarRange_topic"
  uSonarRangeMsg.field_of_view = 0.1; // Need correct value
  uSonarRangeMsg.min_range = 0.05;    // Meters
  uSonarRangeMsg.max_range = 2;       // Meters
}
```

In the _loop_ function, every 500 milliseconds, take a measure with US Sensor convert it in meters and set the value in the _range_ property of _Range message_ object. Also set the timestamp and publish the message.

```c++
uSonarRangeMsg.range = (float)uSonar.ping_cm() / 100;
uSonarRangeMsg.header.stamp = nh.now();
pub_range.publish(&uSonarRangeMsg);
```

At the end of loop the call of method is use to mantain the connection active with the server.

```c++
nh.spinOnce();
```

## Run
After assembling the circuit as in the previous diagram, Arduino Nano must be programmed with the code found [here](https://github.com/bobboteck/B4/blob/master/experiments/ROS-Range-HC-SR04/ROS-Range-HC-SR04.ino), and connected to the USB port of the PINE64.

### Permission for USB/Serial port
After connect the Arduino with a USB cable, run the follow command to check which serial port is used (the USB is used as virtual serial port).

```shell
$ ll /dev/ttyUSB*
```

The response is like this.

```shell
crw-rw---- 1 root dialout 188, 0 Feb 11  2016 /dev/ttyUSB0
```

How you can see, current user not have a right permission to use this port, use the follow command to do the permission.

```shell
$ sudo chmod 666 /dev/ttyUSB0
```

You asked for root password, write them and press [ENTER].

```shell
[sudo] password for YOURUSER:
```

Rewrite command to list device permission.

```shell
$ ll /dev/ttyUSB*
```

Now you can show, that current user have the right permission.

```shell
crw-rw-rw- 1 root dialout 188, 0 Feb 11  2016 /dev/ttyUSB0
```

### Start a topic test with ROS
It's time to start ROS, first open a terminal and run _roscore_.

```shell
$ roscore
```

Open another terminal to run _rosserial_ on _ttyUSB0_:

```shell
$ rosrun rosserial_python serial_node.py /dev/ttyUSB0
```

![rosserial_python](https://github.com/bobboteck/B4/blob/master/experiments/ROS-3-HC-SR04/rosrun-rossserial_python.PNG)
> **This picture need to be updated!!!**

To show the data open another console and run the command below to see the data of _topic_:

```shell
$ rostopic echo uSonarRange_topic
```

The output example is show in picture below.

![uSonarRange_topic](https://github.com/bobboteck/B4/blob/master/experiments/ROS-Range-HC-SR04/ROS-Range-HC-SR04-topic.PNG)

### Use rqt_plot with topic on another PC
Because all the GUI tool require a lot fo CPU (and GPU) power, is not a good idea run it directly on a Robot, but is possible use another PC or VM with more HW resorce, where is installed Ubuntu and ROS and connect it to the ROSCORE that run on the PINE64.
We assume that on PINE64 all the previous commands are still running. In the shell that is running **roscore** you can see the ROS_MASTER_URI.

![ROS_MASTER_URI](https://github.com/bobboteck/B4/blob/master/experiments/ROS-3-HC-SR04/roscore-ros_master_uri.PNG)

On the PC or VM (all the following commands must be performed here) that you are using to run GUI tool open a terminal and run following command.

```shell
$ export ROS_MASTER_URI=http://pine64:11311/
```

The command **export** is used to reference a remote **roscore**, with the parameter **ROS_MASTER_URI**.

Now you can run **rqt_plot** to show grafic data of sensor.

```shell
$ rqt_plot uSonarRange_topic
```

In the picture below the graph of sensor.

![rqt_plot](https://github.com/bobboteck/B4/blob/master/experiments/ROS-Range-HC-SR04/ROS-Range-HC-SR04-rqt_plot.PNG)

Close the rqt_plot windows to terminate the execution and use the same terminal to the next paragraph.

### Use RViz with topic on another PC
In the terminal run a command to execute rviz.

```shell
$ rosrun rviz rviz
```
Now in the rviz window click on the **Add** button placed at the bottom left, in the new window select by topic tab, and in the list select **uSonarRange_topic** and click ok. Make sure in the _Global option->Fixed frame_ is selected also **uSonarRange_topic**, if not change the selection or write it. After on RViz you can see the cone that represents the measurement of the sensor.

![RViz](https://github.com/bobboteck/B4/blob/master/experiments/ROS-Range-HC-SR04/ROS-Range-HC-SR04-rviz.PNG)

### Use RViz with topic and URDF
[URDF](https://github.com/bobboteck/B4/blob/master/b4-description/urdf/b4.urdf)

![RViz URDF](https://github.com/bobboteck/B4/blob/master/experiments/ROS-Range-HC-SR04/ROS-Range-HC-SR04-rviz-on-URDF.jpg)

### VIDEO
[![B4 and HC-SR04 on RViz](http://img.youtube.com/vi/Ju4ZI3U9Tcw/0.jpg)](http://www.youtube.com/watch?v=Ju4ZI3U9Tcw "B4 and HC-SR04 on RViz")