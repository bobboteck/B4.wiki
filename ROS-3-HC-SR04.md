To male a test 
`$ ll /dev/ttyUSB*`

`crw-rw---- 1 root dialout 188, 0 Feb 11  2016 /dev/ttyUSB0`

`$ sudo chmod 666 /dev/ttyUSB0`

`[sudo] password for ubuntu:`

`$ ll /dev/ttyUSB*`

`crw-rw-rw- 1 root dialout 188, 0 Feb 11  2016 /dev/ttyUSB0`

After run roscore:

`$ roscore`

Open another shell 

`$ rosrun rosserial_python serial_node.py /dev/ttyUSB0`

and after run to show data in console:

`rostopic echo SonarOneRange_topic`

