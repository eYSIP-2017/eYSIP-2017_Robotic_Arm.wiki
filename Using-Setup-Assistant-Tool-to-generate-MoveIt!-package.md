Using the MoveIt! Setup Assistant we can generate the SRDF, configuration files, launch files,
and scripts, which is required to configure the move_group node. 

The SRDF file contains details about the arm joints, end effector joints, virtual
joints, and also the collision link pairs. The configuration file contains details about the kinematic solvers, joint limits, controllers, and so on.

# Step 1
* Launch the setup assistant tool using the following command
    
      roslaunch moveit_setup_assistant setup_assistant.launch
* Click on **Create New MoveIt! Configuration Package**
* **Browse** the URDF file for which you want to generate the MoveIt! package and click on **Load**