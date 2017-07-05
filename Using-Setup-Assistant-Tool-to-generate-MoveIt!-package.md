Using the MoveIt! Setup Assistant we can generate the SRDF, configuration files, launch files,
and scripts, which is required to configure the move_group node. 

The SRDF file contains details about the arm joints, end effector joints, virtual
joints, and also the collision link pairs. The configuration file contains details about the kinematic solvers, joint limits, controllers, and so on.

# Step 1 - Load URDF
* Launch the setup assistant tool using the following command
    
      roslaunch moveit_setup_assistant setup_assistant.launch
* Click on **Create New MoveIt! Configuration Package**
* **Browse** the URDF file for which you want to generate the MoveIt! package and click on **Load**

![alt text][scr1]

[scr1]: https://github.com/eYSIP-2017/eYSIP-2017_Robotic_Arm/blob/master/markdown/images/scr1.png

# Step 2 - Generating self collision matrix
* MoveIt! checks for self-collision. This requires high processing time. Some pair of robot links like adjacent links can be safely disabled from collision checking to reduce processing time. In this step the collision matrix will be generated which will specify the robot links for which collision checking has to be done.
* The sampling density is the number of random positions to check for self-collision. The default value is 10,000.
* Click on **Regenerate Default Collision Matrix**

![alt text][scr2]

[scr2]: https://github.com/eYSIP-2017/eYSIP-2017_Robotic_Arm/blob/master/markdown/images/scr2.png

# Step 3 - Adding virtual joint
* Virtual joint is used when base of the arm is not fixed. Virtual joint attaches the base of the arm to a world fixed frame.
* Add a virtual joint as follows:

![alt text][scr3]

[scr3]: https://github.com/eYSIP-2017/eYSIP-2017_Robotic_Arm/blob/master/markdown/images/scr3.png

# Step 4 - Adding planning groups
* A Planning Group is a group of joints for which MoveIt! will generate motion plan to achieve the desired position of the end effector.
* Planning group should contain all the non-fixed joints of the arm (revolute joints in our case) and the links attached to these joints.
* Kinematic chain specifies how the links are connected from the base to the tip of the arm. Here the tip of the arm is the grasping frame (a small cube at the tip of the arm).
* Add a planning group called **arm** and choose the **kdl_kinematics_plugin/KDLKinematicsPlugin** as the inverse kinematics solver for MoveIt!. Leave the remaining parameters to their default values.
* Add the joints and links and specify the kinematic chain as base_link -> grasping_frame.

![alt text][scr4]

[scr4]: https://github.com/eYSIP-2017/eYSIP-2017_Robotic_Arm/blob/master/markdown/images/scr4.png

![alt text][scr5]

[scr5]: https://github.com/eYSIP-2017/eYSIP-2017_Robotic_Arm/blob/master/markdown/images/scr5.png

# Step 5 - Adding robot poses
* We can add some default positions of the arm such as resting pose,etc. The advantage of adding robot poses is that we can directly call these poses whenever required.
* Click on **Add Pose**. Give a name to the pose, select the planning group as **arm** (we only have one) and adjust the position of the arm using the sliders.

![alt text][scr6]

[scr6]: https://github.com/eYSIP-2017/eYSIP-2017_Robotic_Arm/blob/master/markdown/images/scr6.png

# Step 6 - Setup the robot end effector
* In this step we will specify the link name which will be the end effector of the arm.
* In our robotic arm the end-effector link is the **grasping_frame** (a small cube at the tip of the arm). Whenever we want the arm to move to some position, we will specify the (x,y,z) and orientation of the grasping_frame. Then MoveIt! will solve inverse kinematics to obtain joint values to achieve that position of the grasping_frame (end effector).
* Add the planning group for end effector as **arm**.

![alt text][scr7]

[scr7]: https://github.com/eYSIP-2017/eYSIP-2017_Robotic_Arm/blob/master/markdown/images/scr7.png

# Step 7 – Adding passive joints
* Passive joints mean that the joints do not have any actuators. Caster wheels are one of the examples of passive joints. The planner will ignore these kind of joints during motion planning. Here we do not have any passive joint so we can skip this step.

# Step 8 - Add author information
* Add your name and email-id.

![alt text][scr8]

[scr8]: https://github.com/eYSIP-2017/eYSIP-2017_Robotic_Arm/blob/master/markdown/images/scr8.png

# Step 9 - Generating configuration files
* **Browse** to the folder in which you want to save the generated files and press **Generate Package**.
* Then click on **Exit Setup Assistant** to exit the tool.

![alt text][scr9]

[scr9]: https://github.com/eYSIP-2017/eYSIP-2017_Robotic_Arm/blob/master/markdown/images/scr9.png
