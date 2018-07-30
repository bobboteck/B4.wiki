I need to add a US rangefinder to avoid obstacles to the robot. I decide to use an Arduino (Nano) to control 3 US sensors and communicate the measurements made to ROS.

The first test consists in connecting the sensors to Arduni and collecting the data, each of these is connected to two PINs of the controller, one to send the command to perform the measurement (OUT) and the other to wait for the echo response ( IN). The PIN used are respected on the 2nd and 3rd, 4th and 5th, 6th and 7th, as you can see in the [code](https://github.com/bobboteck/B4/blob/acd6cdbd7d68cdbb757ac913096f37787a2e905f/experiments/Test-3-HC-SR04/Test-3-HC-SR04.ino#L20-L24)

The PIN ...

![Test](https://github.com/bobboteck/B4/blob/master/experiments/Test-3-HC-SR04/test-3-hc-sr04-b.png)

The graph of data show ...

![Grafico](https://github.com/bobboteck/B4/blob/master/experiments/Test-3-HC-SR04/Sonar-graph.png)