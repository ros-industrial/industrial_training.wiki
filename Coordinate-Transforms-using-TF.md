>In this exercise, we will explore the terminal and C++ commands used with TF, the transform library.

***

## 1. Motivation
It’s hard to imagine a useful, physical “robot” that doesn’t move itself or watch something else move. A useful application in ROS will inevitably have some component that needs to monitor the position of a part, robot link, or tool. In ROS, the “eco-system” and library that facilitates this is called TF.
TF is a fundamental tool that allows for the lookup the transformation between any connected frames, even back through time. It allows you to ask questions like: “What was the transform between A and B 10 seconds ago.” That’s useful stuff.


## 2. Reference Example
[ROS TF Listener Tutorial](http://wiki.ros.org/tf/Tutorials/Writing%20a%20tf%20listener%20(C%2B%2B))

## 3. Further Information and Resources
[Wiki Documentation](http://wiki.ros.org/tf)

[TF Tutorials](http://wiki.ros.org/tf/Tutorials)

[TF Listener API](http://docs.ros.org/indigo/api/tf/html/)

## 3. Scan-N-Plan Application: Problem Statement
The part pose information returned by our (simulated) camera is given in the optical reference frame of the camera itself. For the robot to do something with this data, we need to transform the data into the robot’s base frame.

Specifically, edit the service callback inside the vision_node to transform the last known part pose from `camera_frame` to the service call’s `target_frame` request field.


## 4. Scan-N-Plan Application: Guidance

 1. Locate the service callback inside the vision_node file.
 
 2. Specify `tf` as a dependency of your core package.

      * Edit `package.xml` and `CMakeLists.txt` as in previous exercises

 3. Add a `tf::TransformListener` object to the vision node (as a class member variable). 

  ``` c++
#include <tf/transform_listener.h>
...
tf::TransformListener listener_;
  ```

 4. For better or worse, ROS uses lots of different math libraries. You’ll need to transform the over-the-wire format of `geometry_msgs::Pose` into a `tf::Transform object`:

 ``` c++
tf::Transform cam_to_target;
tf::poseMsgToTF(p->pose.pose, cam_to_target);
 ```

 5. Use the listener object to perform a lookup between the request.target_frame and the camera_frame from the pose message.

 ``` c++
tf::StampedTransform req_to_cam;
listener_.lookupTransform(req.base_frame, p->header.frame_id, ros::Time(0), req_to_cam);
 ```

 6.	Using the above information, transform the object pose into the target frame.

 ``` c++
tf::Transform req_to_target;
req_to_target = req_to_cam * cam_to_target;
 ```

 7.	Return the transformed pose in the service response. 

 ``` c++
tf::poseTFToMsg(req_to_target, res.pose);
 ```

 8. Run the nodes to test the transforms:
   ```
   roslaunch myworkcell_support workcell.launch
   rosrun myworkcell_core myworkcell_node
   <Ctrl-C> to exit

   rosparam set myworkcell_node/base_frame "table"
   rosrun myworkcell_core myworkcell_node
   (note different frame and pose result)
   ```
<center>

| [< Prev](https://github.com/ros-industrial/industrial_training/wiki/Workcell-XACRO) | [Next >](https://github.com/ros-industrial/industrial_training/wiki/Build-a-Moveit!-Package) |
|:---  | ---:|

</center>