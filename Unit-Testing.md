== Motivation ==
The ROS Scan-N-Plan application is complete.  Now we want to test the program to make sure it behaves as expected. 

== Information and Resources ==
Google Test (C++ XUnit test framework): https://github.com/google/googletest

rostest (ROS wrapper for XUnit test framework): http://wiki.ros.org/rostest

== Scan-N-Plan Application: Problem Statement ==
We have completed and tested our Scan-N-Plan program and we need to release the code to the public. Your goal is to ensure the code we have created conforms to the ROS C++ Style Guide. 

== Scan-N-Plan Application: Guidance ==
=== Configure Package ===
 1. Add a build dependency on roslint to your package's package.xml:
 {{{
<build_depend>roslint</build_depend>
 }}}
 1. Add roslint to catkin REQUIRED COMPONENTS in  CMakeLists.txt:
 {{{
find_package(catkin REQUIRED COMPONENTS
  ...
  roslint
)
 }}}
 1. Invoke roslint function from CMakeLists.txt
 {{{
roslint_cpp()
 }}}

=== Run roslint ===
 1. To run roslint:

 {{{
roscd myworkcell_core
catkin_make --make-args roslint
 }}}