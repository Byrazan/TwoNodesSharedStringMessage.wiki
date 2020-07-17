# Task5: Share a String Message between Two ROS Nodes:

***
### We need to create a ROS Workspace by following these following steps: 

1- Create workspace folder called RazanA_ws <br>
`mkdir RazanA_ws`<br>
 `cd RazanA_ws/`

2- Create a folder called src that ROS packages will reside inside it: <br>
`mkdir src`<br>

3- Initialize the folder as workspace, inside the src type: <br>
`cd src/` <br>
`catkin_init_workspace`

4- At this stage we now want to compile workspace return back to RazanA_ws and type :<br>
`cd ..`<br>
`catkin_make`

***
## Create a New Package:

 To create package go to src and type: `catkin_create_pkg RazanA_package rospy roscpp std_msgs`<br><br>
 Then, compile same go to RazanA_ws and type the following line that will identify the package: `catkin_make ` <br><br>
 
***
## Create a Publisher and Subscriber using Python: 

 First you need to go to package RazanA_package and create new folder called scripts<br>
`cd /scripts`<br>
Secondly, you need to run them go to RazanA_ws and type the following:<br>
`source devel/setup.bash`<br>
`roscore`<br>
`rosrun Aymen_package Publisher.py`<br>
 this line will publish the string message to a topic <br>
`rosrun RazanA_package Subscriber.py`<br>
the previous line will receive the published string message from the topic and print it out <br>

**_If you want, you can see the graph by typing this line in seperate terminal:_** 
`rosrun rqt_graph rqt_graph`