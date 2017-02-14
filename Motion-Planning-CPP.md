>In this exercise, we'll explore MoveIt's C++ interface to programatically move a robot. 

***

## 1. Motivation
Now that we’ve got a working MoveIt! configuration for your workcell and we’ve played a bit in RViz with the planning tools, let’s perform planning and motion in code. This exercise will introduce you to the basic C++ interface for interacting with the MoveIt! node in your own program. There are lots of ways to use MoveIt!, but for simple applications this is the most straight forward.

## 2. Reference Example
[Move Group Interface tutorial](http://docs.ros.org/kinetic/api/moveit_tutorials/html/doc/pr2_tutorials/planning/src/doc/move_group_interface_tutorial.html#setup)

## 3. Further Information and Resources
 * [MoveIt! Tutorials](http://docs.ros.org/kinetic/api/moveit_tutorials/html/)
 * [MoveIt! home-page](http://moveit.ros.org/)

## 4. Scan-N-Plan Application: Problem Statement
In this exercise, your goal is to modify the `myworkcell_core` node to:

 1. Move the robot’s tool frame to the center of the part location as reported by the service call to your vision node.

 2. This Z direction of the part-pose frame faces upward and the Z-direction of the robot’s tool frame points outward. For the robot to point downward at the target, you’ll need to flip the Z axis of the part frame by 180 degrees.

## 5. Scan-N-Plan Application: Guidance

 1. Edit your `myworkcell_node.cpp` to flip the target pose by 180 to create the desired tool pose.

   1. Add `#include <tf/tf.h>` to allow access to the tf library (for frame transforms/utilities).

       * Remember that we already added a dependency on the `tf` package in a previous exercise.

   1. Create a helper function `flipPose()` in the `ScanNPlan` class to flip the reported part frame.

        ```c++
        geometry_msgs::Pose flipPose(const geometry_msgs::Pose& in) const
        {
          tf::Transform in_tf; 
          tf::poseMsgToTF(in, in_tf);
          tf::Quaternion flip_rot(tf::Vector3(1, 0, 0), M_PI);
          tf::Transform flipped = in_tf * tf::Transform(flip_rot); 
          geometry_msgs::Pose out; 
          tf::poseTFToMsg(flipped, out);
          return out;
        }
        ```

   1. In the `ScanNPlan` class's `start` method, use the `flipPose` method to flip the response from the `LocalizePart` service into a new `move_target` variable:
       ```c++
       geometry_msgs::Pose move_target = flipPose(srv.response.pose);
       ```

 1. Use the `MoveGroupInterface` to plan/execute a move to the `move_target` position:

   1. The `MoveGroupInterface` is part of the `moveit_ros_planning_interface` package, so you’ll need to add this as a dependency to your `myworkcell_core` package. Modify your package's `CMakeLists.txt` (2 lines) and `package.xml` (2 lines) as in previous exercises.

   1. Add the appropriate "include" reference to allow use of the `MoveGroupInterface`:
      
      ```c++
      #include <moveit/move_group_interface/move_group_interface.h>
      ``` 

   1. Create a `moveit::planning_interface::MoveGroupInterface` object in the `ScanNPlan` class's `start()` method. It has a single constructor that takes the name of the planning group you defined when creating the workcell moveit package (“manipulator”).

      ```c++
      moveit::planning_interface::MoveGroupInterface move_group("manipulator");
      ```

   1. Set the desired cartesian target position using the `move_group` object’s `setPoseTarget` function. Call the object's `move()` function to plan and execute a move to the target position.

       ```c++
       // Plan for robot to move to part     
       move_group.setPoseTarget(move_target); 
       move_group.move();
       ```

 3. Test the system!

    ``` bash
    catkin build
    roslaunch myworkcell_moveit_config myworkcell_planning_execution.launch
    roslaunch myworkcell_support workcell.launch
    ```

  ---

  > **NOTE: There are some issues with how previous packages are configured that cause the motion to be not what is expected.  Please make the updates below to place the "box" tag in the expected position (on the table)

  1. Edit `workcell.xacro` and change the `world_to_camera` orientation to use a rotation of 3.14159 (instead of 1.57).

    _This points the camera down (at the table), rather than sideways_

  1. Edit `fake_ar_publisher.cpp` and change lines 70-72 to use an offset of (-0.5, 0.0, 0.5), not (0,0,0.5).

    _This points the box offset from the camera centerline_

  1. Edit `myworkcell_node.cpp`, in the `main()` routine:
    1. Add below private node-handle definition: `ros::AsyncSpinner async_spinner(1);`
    1. Add above `app.start(base_frame)`: `async_spinner.start();`
    1. replace `ros::spin()` with `ros::waitForShutdown();`

  ---

 4. More to explore...
    * Add a "Marker" display of topic "/ar_pose_visual" to confirm that the final robot position matches the position published by `fake_ar_publisher`
    * Try repeating the motion planning sequence:
      1. Use the MoveIt rviz interface to move the arm back to the "allZeros" position
      1. Ctrl+C the `workcell.launch` file, then rerun
    * Try updating the `workcell_node`'s `start` method to automatically move back to the `allZeros` position after moving to the AR_target position.  See [here](http://docs.ros.org/kinetic/api/moveit_ros_planning_interface/html/classmoveit_1_1planning__interface_1_1MoveGroup.html) for a list of `move_group`'s available methods.
    * Try moving to an "approach position" located a few inches away from the target position, prior to the final move-to-target.
<center>

| [[< Prev|Motion-Planning-RVIZ]] | [[Next >|Descartes-Path-Planning]] |
|:---  | ---:|

</center>