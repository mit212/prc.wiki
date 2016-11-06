# How different is it from usual programming.
In most programming task, you sit in front of your laptop or desktop equipped with a monitor of appropriate size, mouse and keyboard. However in many robots it is impossible to put a screen that is good for programming for long time because of space constraint, like our robot base. And in the most cases there is no screen but a computer on the robot. Also, the robot moves when you test it. It will be painful to chase your robot while you are programming. So here we list 2 common setups for robot programming besides the one that we did in the previous labs (physically connect monitor and keyboard/mouse to the robot).

# Setups
The idea is to edit files and run commands through network connection. The robot can connect to the me212net router through wifi or Ethernet. Ask TA if you need a wifi dongle. On the other hand, you connect your desktop or laptop also to the router. Then you can use IP address for communication.

## Connect through ssh
```ssh``` is a very powerful tool to remote login another computer and transfer files securely through unsecure network with an IP address and a port number (by default is 22). 
1. find the local IP address of the robot with command 
```
ifconfig
``` 
If it is connected with the ethernet cable then the ip should be 192.168.1.X, where X is robot number + 10. If it is connected with wifi, then it will be random value. It is possible to have both connections exist at the same time. They will have different addresses.

2. On the other computer that is connected to me212net router (a desktop in lab or your laptop), type
```
ssh robot@ip -X  # -X means with GUI
```
It may ask for password. It is written around the battery area in the lab.
Now you can use all the commands that you normally run on the robot:
1. run ```geany [Filename]``` to edit files remotely.
2. run ```rosrun```, ```roslaunch```.
3. run ```pman``` to start processes. Be careful of what commands that you send to the robot. You can only run one pman at a time. 
4. run ```open .``` to open a gui for the current folder.
There are many more things that can be done through ssh.
5. run ```meld file1 file2```,  ```meld folder1 folder2```. This helps you compare and merge files.
6. run ```filezilla```. This help you transfer files. Remember to add port number e.g. 22.


Use rosrun to run system components and use ssh command to run the test program that you are developing
2. Use ROS set rosmasteruri to see rviz


# Robot is a rare resource.

Only have it for short time
Get testing in simulation done. And test on robot the whole thing. Simulator should make sure all the way points are correct. Or some key experiments that not sure whether it will work. E.g gripper will work.
