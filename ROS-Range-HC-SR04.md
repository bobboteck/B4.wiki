In this experiment I used a **Range message** to send data form **Arduino** to **ROS**, and show it on _topic_, _rqt_plot_ and _rviz_ without and with B4's URDF.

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