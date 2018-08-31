In this experiment is used a **Range message** to send data form **Arduino** to **ROS**, and show it on _topic_, _rqt_plot_ and _rviz_ without and with B4's [URDF](https://github.com/bobboteck/B4/blob/master/b4-description/urdf/b4.urdf) model.

## The schema of circuit
...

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
