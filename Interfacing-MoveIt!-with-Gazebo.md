For interfacing the arm in MoveIt! to Gazebo, we need to attach to each planning group a joint trajectory controller which has the FollowJointTrajectoryAction interface.

# Step 1 - Attaching JointTrajectoryController to robot in Gazebo

We have to create a controller configuration file in which we will specify the controller type as JointTrajectoryController and also specify the joints under the controller. The configuration file **trajectory_control.yaml** is located in **/final_gazebo/config** folder. Here is the definition of the file:

![alt text][scr19]

[scr19]: https://github.com/eYSIP-2017/eYSIP-2017_Robotic_Arm/blob/master/markdown/images/scr19.png

We have created a position_controllers/JointTrajectoryController which has an action interface of **FollowJointTrajectory**.




# Step 2 - Configuring moveit_simple_controller_manager 