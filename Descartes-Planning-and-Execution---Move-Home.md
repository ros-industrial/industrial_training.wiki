#pragma section-numbers on
## Funky table formatting is used just so we can explicitly set text properties without modifying the style's CSS sheet
##   - Default H1 heading includes too much whitespace between lines to do a clean title/subtitle
##   - Default style specifies border in both rowstyle and cellstyle, so we have to negate both.
||<tablewidth="100%" tablestyle=""rowstyle="border:none"style="font-size:250%;padding:0;border:none">'''Descartes Plan and Run <<BR>>''' ||
||<rowstyle="border:none"style="font-size:200%;padding:0;border:none">''Exercise 4 - Move Home<<BR>>'' ||


 ||<tablewidth="717px" tableheight="31px" tablestyle="max-width: 60%;"#E5EEFF style="border:solid;border-color:#4A7EBB;border-width:2px;">In this exercise, we'll be using Moveit in order to move the arm ||



||<tablewidth="100%" tablestyle="font-size:80%"rowstyle="border:none"style="border:none">[[../Exercise 3|< Prev]] ||<style="border:none;text-align:right">[[../Exercise 5|Next >]] ||


-----

{{{#!wiki note
'''Remember to activate this exercise:'''<<BR>>
`  training_unit demo_descartes`
}}}

== Locate exercise source file ==

  * Go to the main application source file located in '''plan_and_run/src/plan_and_run_node.cpp'''.
  * In the main program , locate the function call to '''application.moveHome()'''. 
  * Go to the source file for that function located in the '''plan_and_run/src/tasks/move_home.cpp'''. Alternatively, in Eclipse you can click in any part of the function and press "F3" to bring up that file.
  * Comment out the fist line containing the ```//ROS_ERROR_STREAM("Task '"<<__FUNCTION__ <<"' is incomplete. Exiting"); exit(-1);``` entry so that the function doesn't quit immediately.

== Complete Code ==
 * Use the [[http://docs.ros.org/hydro/api/moveit_ros_planning_interface/html/classmoveit_1_1planning__interface_1_1MoveGroup.html#a4c63625e2e9eb5c342d1fc6732bd8cf7|move_group_interface::MoveGroup::move()]] method in order to move() the robot to a target.
 * The [[http://docs.ros.org/indigo/api/moveit_msgs/html/msg/MoveItErrorCodes.html|moveit_msgs::MoveItErrorCodes]] structure contains constants that you can use to check the result after calling the '''move()''' function.
 * Find comment block that starts with ```/*  Fill Code:``` and complete as described .

 * Replace every instance of ```[ COMPLETE HERE ]``` accordingly.

== Build Code and Run ==

 * CD into your catkin workspace and run '''catkin_make'''
 * The run the application launch file
 {{{
roslaunch plan_and_run demo_run.launch
}}}


== API References ==

[setNamedTarget()](http://docs.ros.org/hydro/api/moveit_ros_planning_interface/html/classmoveit_1_1planning__interface_1_1MoveGroup.html#af6850334bb1b4f12e457257550d5f92c)

[moveit::planning_interface::MoveGroup](http://docs.ros.org/hydro/api/moveit_ros_planning_interface/html/classmoveit_1_1planning__interface_1_1MoveGroup.html)
