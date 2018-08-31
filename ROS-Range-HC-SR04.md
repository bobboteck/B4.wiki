In this experiment I used a **Range message** to send data form **Arduino** to **ROS**, and show it on _topic_, _rqt_plot_ and _rviz_ without and with B4's [URDF](https://github.com/bobboteck/B4/blob/master/b4-description/urdf/b4.urdf) model.

## First look at the code
You can see all code [here](https://github.com/bobboteck/B4/blob/master/experiments/ROS-Range-HC-SR04/ROS-Range-HC-SR04.ino), but in this wiki page I report a short description of the most important line.
The first important line is the include at Range.h file, where defined the structure 

```c++
#include <sensor_msgs/Range.h>
```

```c++
sensor_msgs::Range uSonarRangeMsg;
ros::Publisher pub_range("uSonarRange_topic", &uSonarRangeMsg);
```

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

```c++
uSonarRangeMsg.range = (float)uSonar.ping_cm() / 100;
uSonarRangeMsg.header.stamp = nh.now();
pub_range.publish(&uSonarRangeMsg);
```