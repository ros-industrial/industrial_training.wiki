== Motivation ==
The ROS Scan-N-Plan application is complete and tested.  It is important to thoroughly document the code so that other developers may easily understand this program. 

== Information and Resources ==

doxygen generates documentation from annotated source code: http://www.doxygen.org/

rosdoc_lite is a ROS wrapper for doxygen: http://wiki.ros.org/rosdoc_lite

== Scan-N-Plan Application: Problem Statement ==
We have completed and tested our Scan-N-Plan program and we need to release the code to the public.  Your goal is to make documentation viewable in a browser.  You may accomplish this by annotated the myworkcell_core package with doxygen syntax and generating documentation with rosdoc_lite. 

== Scan-N-Plan Application: Guidance ==
=== Annotate the Source Code ===
 1. Open the myworkcell_node.cpp file from the previous example. 
 1. Annotate above the ScanNPlan Class:
{{{
/**
* @brief The ScanNPlan class is a client of the vision and path plan servers.  The ScanNPLan class takes
* these services, computes transforms and published commands to the robot.
*/
class ScanNPlan
}}}
 1. Annotate above the transformPoseClass
{{{
/**
* @brief transformPose performs simple coordinate transformation of a Pose from the reference frame to the world frame
* @param in is the Pose of the object with respect to the base frame
* @return transformed pose with respect to the world frame in geometry_msgs::Pose message format
*/
geometry_msgs::Pose transformPose(const geometry_msgs::Pose& in) const
}}}
 1.  Annotate above the start function
{{{
/**
 * @brief start performs the functionality of the node.  First, start transforms the pose from the reference frame
 * into the world frame.  Second, start sends the new pose to the planner to generate a trajectory.  Lastly, start
 * recieves the trajectory and sends it to the robot for execution.
 */
void start()
}}}
 1. Annotate above the main function
{{{
/**
 * @brief main sets up the node, ScanNPlan class and starts the spinner
 * @param argc ROS uses this to parse remapping arguments from the command line.
 * @param argv ROS uses this to parse remapping arguments from the command line.
 * @TODO add return
 * @return no return
 */
int main(int argc, char** argv)
}}}
 1. Additional annotations may be  placed above private variables or other important code elements.
=== Generate documentation ===
 1. Build the package so we can source it later:
{{{
catkin_make
}}}
 1. Source the package
{{{
source ./devel/setup.bash
}}}
 1. run rosdoc_lite to generate the documentation
{{{
roscd myworkcell_core
rosdoc_lite .
}}}
=== View the Documentation ===
 1.  Open the documentation in a browser:
{{{
firefox doc/html/index.html
}}}
