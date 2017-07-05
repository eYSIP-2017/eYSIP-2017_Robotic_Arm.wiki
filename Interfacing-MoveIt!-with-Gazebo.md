For interfacing the arm in MoveIt! to Gazebo, we need to attach to each planning group a joint trajectory controller which has the FollowJointTrajectoryAction interface.

# Step 1 - Attaching JointTrajectoryController to robot in Gazebo

We have to create a controller configuration file in which we will specify the controller type as JointTrajectoryController and also specify the joints under the controller. The configuration file **trajectory_control.yaml** is located in **/final_gazebo/config/** folder. Here is the definition of the file:

![alt text][scr19]

[scr19]: https://github.com/eYSIP-2017/eYSIP-2017_Robotic_Arm/blob/master/markdown/images/scr19.png

We have created a position_controllers/JointTrajectoryController which has an action interface of **FollowJointTrajectory**.

Now we need to load the controller along with the Gazebo simulation. To do this we will create a launch file **robotic_arm_bringup_gazebo.launch**. This file is located in **/final_gazebo/launch/** folder. Here is the definition of the launch file:

![alt text][scr20]

[scr20]: https://github.com/eYSIP-2017/eYSIP-2017_Robotic_Arm/blob/master/markdown/images/scr20.png

This launch file spawns the robot model in Gazebo, publishes the joint states and attaches the trajectory controller.
To launch the file type the following command in the terminal:

    roslaunch final_gazebo robotic_arm_bringup_gazebo.launch

The list of topics generated is as follows:

![alt text][scr21]

[scr21]: https://github.com/eYSIP-2017/eYSIP-2017_Robotic_Arm/blob/master/markdown/images/scr21.png

We can see that an **action server** is started under the controller's name with the namespace of **follow_joint_trajectory**. MoveIt! will talk to this **action server** whenever it needs to execute a trajectory on the real robot or Gazebo.

# Step 2 - Configuring moveit_simple_controller_manager

Now we need to do control the arm in  Gazebo using MoveIt!. To do this, first we need to create a configuration file for talking with the trajectory controller in Gazebo from MoveIt!. Configuration file **controllers.yaml** is located in **/final_config/config/**. Here is the definition of the file:

![alt text][scr22]

[scr22]: https://github.com/eYSIP-2017/eYSIP-2017_Robotic_Arm/blob/master/markdown/images/scr22.png

In this configuration file we tell MoveIt! the name of the **Action Server** that was created in the previous step. 