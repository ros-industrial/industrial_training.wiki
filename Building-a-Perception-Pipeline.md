## page was renamed from indigo/Exercises/4.6
#pragma section-numbers on
## Funky table formatting is used just so we can explicitly set text properties without modifying the style's CSS sheet
##   - Default H1 heading includes too much whitespace between lines to do a clean title/subtitle
##   - Default style specifies border in both rowstyle and cellstyle, so we have to negate both.
||<tablewidth="100%"rowstyle="border:none"style="font-size:250%;padding:0;border:none">'''Exercise 4.5''' ||
||<rowstyle="border:none"style="font-size:200%;padding:0;border:none">''Building a Perception Pipeline<<BR>>'' ||


 ||<tablestyle="max-width:60%"#E5EEFF style="border:solid;border-color:#4A7EBB;border-width:2px;            ">In this exercise, we will fill in the appropriate pieces of code to build a perception pipeline. The end goal will be to broadcast a transform with the pose information of the object of interest. ||



||<tablewidth="100%" tablestyle="font-size:80%"rowstyle="border:none"style="border:none">[[../4.4|< Prev]] ||<style="border:none;text-align:right">[[../4.5a|Next >]] ||


-----

{{{#!wiki note
'''Remember to activate this exercise:'''<<BR>>
`  training_unit 4.5`

''Use the `Comments` link in the header to show additional hints.''

'''If you are using Eclipse for your IDE, you need to build with this command:''' `catkin_make --force-cmake -G"Eclipse CDT4 - Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug -DCMAKE_ECLIPSE_MAKE_ARGUMENTS=-j8`
}}}
== Intro (review provided code) ==
Most of the infrastructure for a ros node has already been completed for you; the focus of this exercise is the perception algorithms/pipleline. The CMakelists.txt and package.xml are complete and an executable has been provided. You could run the executable as is, but you would get errors. At this time we will explore the source code that has been provided - browse the provided perception_node.cpp file. The following are highlights of what is included.

 i. Headers: <<BR>> '''Note - '''You will have to uncomment the PCL related headers as you go

 i. int main():<<BR>>  The main function has been provided along with a while loop within the main function

 i. ROS initialization<<BR>>  Both ros::init and ros::NodeHandle have been called/initialized. Additionally there is a private nodehandle to use if you want to get parameters from a launch file within the node's namespace.

 i. Set up parameters<<BR>>  Currently there are three parameters included in the example and they are strings which represent the world frame, the camera frame and the topic being published by the camera. It would be easy to write up a few nh.getParam lines which would read these parameters in from a launch file. If you have the time, you should set this up because there will be many parameters for the pcl methods that would be better adjusted via a launch file that hardcoded.

 i. Set up publishers<<BR>>  Two publishers have been set up to publish ros messages for point clouds. It is often useful to visualize your results when working with image or point cloud processing.
 {{{#!wiki comment
I would set up a publisher for each type of filter performed
}}}
 i. Listen for PointCloud2 (within while loop)<<BR>>  Typically one would listen for a ros message using the ros subscribe method with a callback function, as done [[http://wiki.ros.org/pcl/Tutorials|here]]. However it is often useful to do this outside of a callback function, so we show an example of listening for a message using ros::topic::waitForMessage.

 i. Transform PointCloud2 (within while loop)<<BR>>
 While we could work in the camera frame, things are more understandable/useful if we looking at the points of a point cloud in an xyz space that makes more sense with our environment. In this case we are transforming the points from the camera frame to a world frame. 

 i. Convert PointCloud2 (ROS to PCL) (within while loop)

 i. Convert PointCloud2 (PCL to ROS) and publish (within while loop)<<BR>>
 This step is not necessary, but visualizing point cloud processing results is often useful, so conversion back into a ROS type and creating the ROS message for publishing is done for you. 

So it seems that a lot has been done! Should be easy to finish up... All you need to do is fill in the middle section.

== Primary Task: Filling in the blanks ==
The task of filling in the middle section containing the perception algorithms is an iterative process, so each step has been broken up into its own sub-task page, but all steps  should be completed in order to consider Exercise 4.5 complete. <<BR>> 
'''[[../4.5a|Start Coding Perception Pipeline]]'''
