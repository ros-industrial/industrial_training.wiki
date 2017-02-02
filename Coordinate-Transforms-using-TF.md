# Motivation
It’s hard to imagine a useful, physical “robot” that doesn’t move itself or watch something else move. A useful application in ROS will inevitably have some component that needs to monitor the position of a part, robot link, or tool. In ROS, the “eco-system” and library that facilitates this is called TF.
TF is a fundamental tool that allows for the lookup the transformation between any connected frames, even back through time. It allows you to ask questions like: “What was the transform between A and B 10 seconds ago.” That’s useful stuff.


# Reference Example
[ROS TF Listener Tutorial](http://wiki.ros.org/tf/Tutorials/Writing%20a%20tf%20listener%20(C%2B%2B))

# Further Information and Resources
[Wiki Documentation](http://wiki.ros.org/tf)

[TF Tutorials](http://wiki.ros.org/tf/Tutorials)

[TF Listener API](http://docs.ros.org/indigo/api/tf/html/)

# Scan-N-Plan Application: Problem Statement
The part pose information returned by our (simulated) camera is given in the optical reference frame of the camera itself. For the robot to do something with this data, we need to transform the data into the robot’s base frame.

Specifically, edit the service callback inside the vision_node to transform the last known part pose from `camera_frame` to the service call’s `target_frame` request field.


# Scan-N-Plan Application: Guidance

 1. Locate the service callback inside the vision_node file.
 
 2. Specify `tf` as a dependency of your core package.

 3. Add a `tf::TransformListener` object to the vision node. 

   This can either be at global scope if your vision node is implemented with free functions, a member of your class if you went that route, or even a static variable inside the callback itself if you’re feeling frisky.

  ``` c++
#include <tf/transform_listener.h>
tf::TransformListener listener;
  ```

 4. For better or worse, ROS uses lots of different math libraries. You’ll need to transform the over-the-wire format of `geometry_msgs::Pose` into a `tf::Transform object`. This can be done with the commands:

 ``` c++
tf::poseMsgToTF(ros_msg, tf);
tf::poseTFtoMsg(tf, ros_msg);
 ```

 5. Use the listener object to perform a lookup between the request.target_frame and the camera_frame from the pose message.

 ``` c++
listener_.lookupTransform(<const std::string &target_frame, const std::string &source_frame, const ros::Time &time, StampedTransform &transform>);
 ```

 6.	Using the above information, transform the object pose into the target frame.

 ``` c++
Base_to_object = base_to_camera * camera_to_object 
 ```

 7.	Return the transformed pose in the service response. 

 ``` c++
tf::Transform cam_to_target; // from camera to target
tf::poseMsgToTF(pose.pose, cam_to_target); // source, target
… // tf lookup code base_to_camera
tf::Transform base_to_target = base_to_camera * cam_to_target;
geometry_msgs::Pose out_pose;
tf::poseTFToMsg(base_to_target, out_pose);
request.pose = out_pose;  
 ```
<center>

| [< Prev](https://github.com/ros-industrial/industrial_training/wiki/Workcell-XACRO) | [Next >](https://github.com/ros-industrial/industrial_training/wiki/Build-a-Moveit!-Package) |
|:---  | ---:|

</center>