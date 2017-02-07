>The Actions session is an instructor led demonstration, please refer to the [slides](https://github.com/AustinDeric/industrial_training/blob/kinetic-devel/training/slides/ROS-I%20Basic%20Developers%20Training%20-%20Session%202.pdf)

***

## 1. Reference instructions found on 
[http://www.ros.org/wiki/actionlib_tutorials/Tutorials/SimpleActionServer(ExecuteCallbackMethod)](http://www.ros.org/wiki/actionlib_tutorials/Tutorials/SimpleActionServer%28ExecuteCallbackMethod%29)

[http://www.ros.org/wiki/actionlib_tutorials/Tutorials/SimpleActionClient](http://www.ros.org/wiki/actionlib_tutorials/Tutorials/SimpleActionClient)

## 2. Action definition

  1. '''Edit''' `src/lesson_actions/action/Fibonacci.action` to contain these lines:

 ```
int32 order
---
int32[] sequence
---
int32[] sequence}}}
 ```

The "---" are necessary lines. If they are missing, or commented, the build will fail.

## 3. Action Server

  1. '''Edit''' `src/lesson_actions/src/fibonacci_server.cpp`.
  Uncomment key instructions as we discuss their function.
lines 3, 11, 14, 15, 23, 44, 47, 51, 52, 62 need to be uncommented


## 4. Action client

  1. '''Edit''' `src/lesson_actions/src/fibonacci_client.cpp`.
  Uncomment key instructions as we discuss their function.
lines 4, 11, 14, 18, 19, 20, 23, 27 need to be uncommented 


## 5. Build action and client/server files
  1. Uncomment the following lines in the `src/lesson_actions/package.xml` file:
   1. '''Lines: 44-46, 48-50''' - The dependencies for actions. 

 ``` xml
<buildtool_depend>catkin</buildtool_depend>
<build_depend>roscpp</build_depend>
<build_depend>message_generation</build_depend>
<build_depend>actionlib</build_depend>
<build_depend>actionlib_msgs</build_depend>

<run_depend>roscpp</run_depend>
<run_depend>message_runtime</run_depend>
<run_depend>actionlib</run_depend>
<run_depend>actionlib_msgs</run_depend>
 ```

  1. Uncomment the following lines in the `src/lesson_actions/CMakeLists.txt` file: 

   1. '''Lines: 9, 10, 11''' - The build dependencies for actions. 

 ``` cmake
## Find catkin macros and libraries
## if COMPONENTS list like find_package(catkin REQUIRED COMPONENTS xyz)
## is used, also find other catkin packages
find_package(catkin REQUIRED COMPONENTS 
  roscpp
  message_generation
  actionlib_msgs
  actionlib
)
 ```
   1. '''Line: 42''' - The list of actions to be generated.

 ``` cmake
## Generate actions in the 'action' folder
add_action_files(FILES Fibonacci.action)
 ```

   1. '''Line: 45''' - The command to generate the actions.

 ``` cmake
## Generate added messages and services with any dependencies listed here
generate_messages(DEPENDENCIES std_msgs)
 ```

   1. '''Lines: 60-62''' - The catkin runtime dependency for `message_runtime`.

 ``` cmake
## The catkin_package macro generates cmake config files for your package
## Declare things to be passed to dependent projects
## LIBRARIES: libraries you create in this project that dependent projects also need
## CATKIN_DEPENDS: catkin_packages dependent projects also need
## DEPENDS: system dependencies of this project that dependent projects also need
catkin_package(
   INCLUDE_DIRS include
 #  LIBRARIES lesson_simple_topic
   CATKIN_DEPENDS 
     roscpp 
     message_runtime
     actionlib_msgs
     actionlib
#  DEPENDS system_lib
)
 ```

   1. '''Lines: 84, 88''' - CMake target dependencies to ensure actions are generated before the executables.

 ``` cmake
add_executable(fibonacci_server src/fibonacci_server.cpp)
target_link_libraries(fibonacci_server ${catkin_LIBRARIES})
add_dependencies(fibonacci_server ${PROJECT_NAME}_generate_messages_cpp)

add_executable(fibonacci_client src/fibonacci_client.cpp)
target_link_libraries(fibonacci_client ${catkin_LIBRARIES})
add_dependencies(fibonacci_client ${PROJECT_NAME}_generate_messages_cpp)
 ```

  1. Save and '''close''' the file.

  1. '''Build''' the package

   1. `cd` into the parent directory of `src/lesson_simple_topic`

   1. Run
```
catkin build --cmake-args -G 'CodeBlocks - Unix Makefiles'`
```

## 6. Use the action

  1. Run each the following commands in their own terminals:

```
roscore
rosrun lesson_actions fibonacci_server
rostopic echo /fibonacci/feedback
rosrun lesson_actions fibonacci_client
```
<center>

| [< Prev](https://github.com/ros-industrial/industrial_training/wiki/Services) | [Next >](https://github.com/ros-industrial/industrial_training/wiki/ROS-Launch-Files) |
|:---  | ---:|

</center>
