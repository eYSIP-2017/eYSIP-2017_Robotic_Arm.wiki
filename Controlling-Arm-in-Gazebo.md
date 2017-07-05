To move the robot in Gazebo we need to assign a ROS controller to each joint. ROS controllers are provided by the package called ros_control. A controller is responsible for taking commands to move the joint and for publishing the joint state. 

In order to actuate the robot using ROS controllers, we should define the **transmission** element in the **URDF file** to link actuators to joints. The macro used in the URDF for transmission is as follows:
