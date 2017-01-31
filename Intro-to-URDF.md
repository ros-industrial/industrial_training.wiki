#pragma section-numbers on
## Funky table formatting is used just so we can explicitly set text properties without modifying the style's CSS sheet
##   - Default H1 heading includes too much whitespace between lines to do a clean title/subtitle
##   - Default style specifies border in both rowstyle and cellstyle, so we have to negate both.
||<tablewidth="100%" tablestyle=""rowstyle="border:none"style="font-size:250%;padding:0;border:none">'''Exercise 2.0''' ||
||<rowstyle="border:none"style="font-size:200%;padding:0;border:none">''Introduction to URDF'' ||


 ||<tablestyle="max-width:60%"#E5EEFF style="border:solid;border-color:#4A7EBB;border-width:2px;">In this exercise, we will explore how to describe a robot in the URDF format. ||






-----

== Motivation ==
Many of the coolest and most useful capabilities of ROS and its community involve things like collision checking and dynamic path planning. It’s frequently useful to have a code-independent, human-readable way to describe the geometry of robots and their cells. Think of it like a textual CAD description: “part-one is 1 meter left of part-two and has the following triangle-mesh for display purposes.”
The Unified Robot Description Format (URDF) is the most popular of these formats today. This module will walk you through creating a simple robot cell that we’ll expand upon and use for practical purposes later.

== Reference Example ==

URDF from Scratch Tutorial: [[http://wiki.ros.org/urdf/Tutorials/Building a Visual Robot Model with URDF from Scratch|Here]]

== Further Information and Resources ==

XML Specification: http://wiki.ros.org/urdf/XML

ROS Tutorials: http://wiki.ros.org/urdf/Tutorials

XACRO Extensions: http://wiki.ros.org/xacro

SolidWorks to URDF Exporter: http://wiki.ros.org/sw_urdf_exporter

== Scan-N-Plan Application: Problem Statement ==
We have the software skeleton of our Scan-N-Plan application, so let’s take the next step and add some physical context. The geometry we describe in this exercise will be used to:
 1.	Perform collision checking
 2.	Understand robot kinematics
 3.	Perform transformation math
Your goal is to describe a workcell that features:
 1.	An origin frame called {{{world}}}
 2.	A separate frame with “table” geometry (a flat rectangular prism)
 3.	A frame (geometry optional) called {{{camera_frame}}} that is oriented such that it's Z axis is aligned with the X axis of {{{world}}}.


{{attachment:ex2_0_goal.jpg}}

== Scan-N-Plan Application: Guidance ==

 1.	It’s customary to put describing files that aren’t code into their own “support” package. URDF’s typically go into their own subfolder ''urdf/''. See [[https://github.com/ros-industrial/abb/tree/indigo-devel/abb_irb2400_support|this]] example of an ABB 2400 support package. Add a {{{urdf}}} sub-folder to your application support package.
 3.	Create a new file that ends in .urdf inside the {{{urdf/}}} folder and insert the following XML skeleton:
 {{{
 <?xml version="1.0" ?>
 <robot name="table">

 </robot>
 }}}
 6.	To visualize your work-cell as it develops, run:
 {{{
 roslaunch urdf_tutorial xacro_display model:=<RELATIVE_PATH_TO_URDF>
 }}}
 {{{#!wiki note
If nothing shows up in Rviz, you may need to change the base frame in RVIZ (left panel at top) to the name of one of the links in your model.
 }}}

 4.	Add the required links. See [[https://github.com/ros-industrial/abb/blob/indigo-devel/abb_irb2400_support/urdf/irb2400_macro.xacro#L56-L71|this]] example from an ABB2400.
   a. Add the {{{world}}} frame.

   a. Add the {{{table}}} frame, and be sure to specify both collision & visual geometry tags. See the {{{box}}} type in the XML specification.

   a. Add the {{{camera_frame}}} frame. You'll need to specify an {{{rpy}}} tag inside the associated joint {{{origin}}} tag.
 5.	Connect your links with a fixed joint.
