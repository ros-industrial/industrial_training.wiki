>In this exercise, we'll explore MoveIt's C++ interface to programatically move a robot. 

***

## 1. Motivation
Now that we’ve got a working MoveIt! configuration for your workcell and we’ve played a bit in RViz with the planning tools, let’s perform planning and motion in code. This exercise will introduce you to the basic C++ interface for interacting with the MoveIt! node in your own program. There are lots of ways to use MoveIt!, but for simple applications this is the most straight forward.

## 2. Reference Example
[MoveIt! planning interface tutorial](http://docs.ros.org/indigo/api/moveit_tutorials/html/doc/pr2_tutorials/planning/src/doc/move_group_interface_tutorial.html#setup)

## 3. Further Information and Resources
[MoveIt! Tutorials](http://docs.ros.org/indigo/api/moveit_tutorials/html/)

[MoveIt! home-page](http://moveit.ros.org/)

## 4. Scan-N-Plan Application: Problem Statement
In this exercise, your goal is to modify the myworkcell_core node to:

 1. Move the robot’s tool frame to the center of the part location as reported by the service call to your vision node.

 2. This Z direction of the part-pose frame faces upward and the Z-direction of the robot’s tool frame points outward. For the robot to point downward at the target, you’ll need to flip the Z axis of the part frame by 180 degrees.

## 5. Scan-N-Plan Application: Guidance

 1. The simple MoveIt! planning interface is part of the moveit_ros_planning_interface package, so you’ll need to add this as a dependency to your myworkcell_core package. Modify your CMakeLists.txt and package.xml file accordingly.
 
   * File: CMakeLists.txt
     * Addition

        ```cmake
        moveit_ros_planning_interface
        ```
     * Result

        ```cmake
        find_package(catkin REQUIRED COMPONENTS
          roscpp
          message_generation
          fake_ar_publisher
          std_msgs
          geometry_msgs
          tf
          moveit_ros_planning_interface
        )
        ```

   * File: package.xml
     * Addition

        ``` xml
        <build_depend>moveit_ros_planning_interface</build_depend>
        <run_depend>moveit_ros_planning_interface</run_depend>
        ```

 2. Make the following modification to your `myworkcell_node.cpp`
    * Create a helper function “transformPose()” in the ScanNPlan class to flip the Z-axis of the part frame 180 degrees.

        ```c++
        geometry_msgs::Pose transformPose(const geometry_msgs::Pose& in) const
        {
          tf::Transform in_world; 
          tf::poseMsgToTF(in, in_world);
          tf::Quaternion flip_z(tf::Vector3(1, 0, 0), M_PI);
          tf::Transform flip (flip_z);
          in_world = in_world * flip; 
          geometry_msgs::Pose msg; 
          tf::poseTFToMsg(in_world, msg);
          return msg;
        }
        ```

   * Add required include
      
      ```c++
      #include <moveit/move_group_interface/move_group.h>
      ``` 
   * Create a `moveit::planning_interface::MoveGroup` object in the `start()` function at the end. It has a single constructor that takes the name of the move-group you defined during the wizard portion of the tutorial (“manipulator”).

      ```c++
      moveit::planning_interface::MoveGroup group("manipulator");
      ```

    * Set the pose target of your robot using the MoveGroup object’s setPoseTarget() function. Execute motion using the group’s “move()” function.

       ```c++
       srv.response.pose = transformPose(srv.response.pose);
       // Plan for robot to move to part     
       group.setPoseTarget(srv.response.pose); 
       group.move();
       ```

 3. Test the system!
    * Terminal 1:

       ```bash
       roslaunch myworkcell_moveit_config myworkcell_planning_execution.launch 
       ```
    * Terminal 2:

       ```bash
       rosrun fake_ar_publisher fake_ar_blisher_node 
       ```
    * Terminal 3:

       ```bash
       rosrun myworkcell_core vision_node
       ```
    * Terminal 4:

       ```bash
       rosrun myworkcell_core myworkcellode
       ```

<center>

| [< Prev](https://github.com/ros-industrial/industrial_training/wiki/Motion-Planning-RVIZ) | [Next >](https://github.com/ros-industrial/industrial_training/wiki/Descartes-Path-Planning) |
|:---  | ---:|

</center>