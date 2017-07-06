In the previous tutorial we saw how to control a robot in Gazebo using MoveIt!. In this tutorial we will see how to interface MoveIt! with real robotic arm.

# Joint Trajectory Action Controller (JTAC)

We have seen how to control individual joint by sending command to the Joint Position Controller attached to it. ROS defines a more powerful method for controlling the movements of multiple joints simultaneously called the Joint Trajectory Action Controller (JTAC). The JTAC is designed to accept an entire joint trajectory as input. A joint trajectory is a list or sequence of joint positions, velocities, accelerations and efforts for each joint over a period of time.

Here is the documentation of **trajectory_msgs/JointTrajectory Message** : http://docs.ros.org/kinetic/api/trajectory_msgs/html/msg/JointTrajectory.html

# Steps involved in path planning and execution
* The desired end effector pose is sent to MoveIt using **RViz GUI Plugin or C++/Python Script or through command-line interface** provided by MoveIt!
* MoveIt! generates the motion plan in the from of **trajectory_msgs/JointTrajectory message**.
* MoveIt! sends the trajectory to the **Joint Trajectory Action Controller** by connecting to the **follow_joint_trajectory topic**.

# Steps to interface Dynamixel AX-12A with ROS package dynamixel_motor

Now we need to implement the Joint Trajectory Action Controller on our real robot which will process the trajectory_msgs/JointTrajectory Message sent by MoveIt!. 

For this we use the **ROS package dynamixel_motor**. This package provides the implementation of Joint Trajectory Action Controller for dynamixel motors.

Refer http://wiki.ros.org/dynamixel_controllers/Tutorials for detailed tutorials on dynamixel_motor package.

## Step 1 - Connecting to Dynamixel 

* Create a launch file to start up the controller manager that will connect to the motors and publish raw feedback data (e.g. current position, goal position, error, etc.) at a specified rate. Here is the definition of  