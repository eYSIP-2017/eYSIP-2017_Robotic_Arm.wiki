MoveIt! provides RViz GUI plugin which can be used to generate motion plans and can directly interact with the robot. There is a demo launch file in the package to explore all the functionalities of this package.

    roslaunch final_config demo.launch

The following window should open:

![alt text][scr10]

[scr10]: https://github.com/eYSIP-2017/eYSIP-2017_Robotic_Arm/blob/master/markdown/images/scr10.png

There are several tabs on the Motion Planning window, such as Context, Planning, and so on. The default tab is the Context tab and we can see the default Planning Library as OMPL, which is shown in green. It indicates that MoveIt! successfully loaded the motion planning library. If it is not loaded, we can't perform motion planning.

Next is the Planning tab. This is one of the frequently used tabs used to assign the Start State, Goal State Plan a path, and execute the path. Shown next is the GUI of the Planning tab:

![alt text][scr11]

[scr11]: https://github.com/eYSIP-2017/eYSIP-2017_Robotic_Arm/blob/master/markdown/images/scr11.png

We can assign the start state and the goal state of the robot under the Query panel. Using the Plan button, we can plan the path from the start to the goal state, and if the planning is successful, we can execute it. By default, execution is done on fake controllers. We can change these controllers into trajectory controllers for executing the planned trajectory in Gazebo or the real robot.

We can set the starting and the goal position of the robot end effector by using the interactive marker attached on the arm gripper. We can translate and rotate the marker pose, and if there is a planning solution, we can see an arm in orange colour. In some situations, the arm will not move even the end effector marker pose moves, and if the arm does not come to the marker position, we can assume that there is no IK solution in that pose. We may need more DOF to reach there or there might be some collision between the links.

![alt text][scr13]

[scr13]: https://github.com/eYSIP-2017/eYSIP-2017_Robotic_Arm/blob/master/markdown/images/scr13.png