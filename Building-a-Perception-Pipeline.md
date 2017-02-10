>In this exercise, we will fill in the appropriate pieces of code to build a perception pipeline. The end goal will be to broadcast a transform with the pose information of the object of interest. ||

***

## 1. Intro
Most of the infrastructure for a ros node has already been completed for you; the focus of this exercise is the perception algorithms/pipleline. The CMakelists.txt and package.xml are complete and an executable has been provided. You could run the executable as is, but you would get errors. At this time we will explore the source code that has been provided - browse the provided perception_node.cpp file. The following are highlights of what is included.

 1. Headers:

 1. int main():
The main function has been provided along with a while loop within the main function

 1. ROS initialization:
Both ros::init and ros::NodeHandle have been called/initialized. Additionally there is a private nodehandle to use if you want to get parameters from a launch file within the node's namespace.

 1. Set up parameters:
Currently there are three parameters included in the example and they are strings which represent the world frame, the camera frame and the topic being published by the camera. It would be easy to write up a few nh.getParam lines which would read these parameters in from a launch file. If you have the time, you should set this up because there will be many parameters for the pcl methods that would be better adjusted via a launch file that hardcoded.

 1. Set up publishers:
Two publishers have been set up to publish ros messages for point clouds. It is often useful to visualize your results when working with image or point cloud processing.

 1. Listen for PointCloud2 (within while loop):
Typically one would listen for a ros message using the ros subscribe method with a callback function, as done <http://wiki.ros.org/pcl/Tutorials>. However it is often useful to do this outside of a callback function, so we show an example of listening for a message using ros::topic::waitForMessage.

 1. Transform PointCloud2 (within while loop):
While we could work in the camera frame, things are more understandable/useful if we looking at the points of a point cloud in an xyz space that makes more sense with our environment. In this case we are transforming the points from the camera frame to a world frame. 

 1. Convert PointCloud2 (ROS to PCL) (within while loop)

 1. Convert PointCloud2 (PCL to ROS) and publish (within while loop):
This step is not necessary, but visualizing point cloud processing results is often useful, so conversion back into a ROS type and creating the ROS message for publishing is done for you. 

So it seems that a lot has been done! Should be easy to finish up... All you need to do is fill in the middle section.

## 2. Primary Task: Filling in the blanks
The task of filling in the middle section containing the perception algorithms is an iterative process, so each step has been broken up into its own sub-task page, but all steps  should be completed in order to consider Exercise 4.5 complete.

<center>

| [< Prev](https://github.com/ros-industrial/industrial_training/wiki/Introduction-to-Perception) | [Home](https://github.com/ros-industrial/industrial_training/wiki/ROS-Industrial-(Kinetic)-Training-Exercises) |
|:---  | ---:|

</center> 