>In this exercise, we will use what was learned in the previous exercises by creating a Descartes planner to create a robot path.

***

## 1. Motivation
MoveIt! is a framework meant primarily for performing "free-space" motion where the objective is to move a robot from point A to point B and you don't particularly care about how that gets done. These types of problems are only a subset of frequently performed tasks. Imagine any manufacturing ''process'' like welding or painting. You very much care about where that tool is pointing the entire time the robot is at work.

This tutorial introduces you to Descartes, a ''Cartesian'' motion planner meant for moving a robot along some process path. It's only one of a number of ways to solve this kind of problem, but it's got some neat properties:
 * It's deterministic and globally optimum (to a certain search resolution).
 * It can search redundant degrees of freedom in your problem (say you have 7 robot joints or you have a process where the tool's Z-axis rotation doesn't matter).

## 2. Reference Example
[Descartes Tutorial](http://wiki.ros.org/descartes/Tutorials/Getting%20Started%20with%20Descartes)

## 3. Further Information and Resources
[Descartes Wiki](http://wiki.ros.org/descartes)

APIs:

[descartes_core::!PathPlannerBase](http://docs.ros.org/indigo/api/descartes_core/html/classdescartes__core_1_1PathPlannerBase.html)

[descartes_planner::!DensePlanner](http://docs.ros.org/indigo/api/descartes_planner/html/classdescartes__planner_1_1DensePlanner.html)

[descartes_planner::!SparsePlanner](http://docs.ros.org/indigo/api/descartes_planner/html/classdescartes__planner_1_1SparsePlanner.html)

## 4. Scan-N-Plan Application: Problem Statement
In this exercise, you will add a new node to your Scan-N-Plan application, based on a reference template, that:
 1. Takes the nominal pose of the marker as input through a ROS service.
 2. Produces a joint trajectory that commands the robot to trace the perimeter of the marker (as if it is dispensing adhesive).

## 5. Scan-N-Plan Application: Guidance
In the interest of time, we've included a file, `descartes_node.cpp`, that:
 1. Defines a new node & accompanying class for our Cartesian path planning.
 2. Defines the actual service and initializes the Descartes library.
 3. Provides the high level work flow (see planPath function).

Left to you are the details of:
 1. Defining a series of Cartesian poses that comprise a robot “path”.
 2. Translating those paths into something Descartes can understand.

To proceed:
 1. Clone Descartes repository into your workspace src/ directory.
     
     ```bash
     git clone -b kinetic-devel https://github.com/ros-industrial-consortium/descartes.git
     ```


 2. Copy over the `ur5_demo_descartes` package into your workspace src/ directory.

     ```bash
     cp -r /home/ros-industrial/industrial_training/exercises/4.1/src/ur5_demo_descartes .
     ```

 3. Copy over the `descartes_node_unfinished.cpp` into your core package's src/ folder and rename it `descartes_node.cpp`.

     ```bash
     cp /home/ros-industrial/industrial_training/exercises/4.1/src/descartes_node_unfinished.cpp descartes_node.cpp
     ```

 4.	Add dependencies in the CMakeLists.txt & package.xml files:
    * CMakeLists.txt:  
     
       ```cmake
       ur5_demo_descartes
       descartes_trajectory
       descartes_planner
       descartes_utilities
       ```
    * package.xml:
       
       ```xml
       <build_depend>ur5_demo_descartes</build_depend>
       <build_depend>descartes_trajectory</build_depend>
       <build_depend>descartes_planner</build_depend>
       <build_depend>descartes_utilities</build_depend>
       <run_depend>ur5_demo_descartes</run_depend>
       <run_depend>descartes_trajectory</run_depend>
       <run_depend>descartes_planner</run_depend>
       <run_depend>descartes_utilities</run_depend>
       ```
 5. Add a new executable for descartes_node.cpp in the core package's CMakeLists.txt.
     
     ```cmake
     add_executable(descartes_node src/descartes_node.cpp)
     add_dependencies(descartes_node ${${PROJECT_NAME}_EXPORTED_TARGETS} ${catkin_EXPORTED_TARGETS})
     target_link_libraries(descartes_node ${catkin_LIBRARIES})
     ```

 6. Next copy over the `PlanCartesianPath.srv` into the core package's srv/ directory.
     
     ```bash
     cp /home/ros-industrial/industrial_training/exercises/4.1/srv/PlanCartesianPath.srv .
     ```

 7. Add the service below to the `add_service_file()` in the core package's CMakeLists.txt file.

     ```cmake
     PlanCartesianPath.srv
     ```
     
 8. Add the dependency below to both the `find_package()` and `generate_messages()` in the core package's CMakeLists.txt file.

     ```cmake
     trajectory_msgs
     ``` 

 9. Search for the TODO commands in the Descartes node file and expand on those areas.
   
Hints:
 * The path we define in makeToolPoses() is relative to some known reference point on the part you are working with. So a tool pose of (0, 0, 0) would be exactly at the reference point, and not at the origin of the world coordinate system.
 * In makeDescartesTrajectorty(...) we need to convert the relative tool poses into world coordinates using the “ref” pose.
 * In makeTolerancedCartesianPoint(...) consider the following documentation for specific implementations of common joint trajectory points:
   * <http://docs.ros.org/indigo/api/descartes_trajectory/html/>

Solutions:
 * Add the rest of the Cartesian path
       
    ```c++
    Eigen::Vector3d bot_right (-half_side, -half_side, 0);
    Eigen::Vector3d top_right (half_side, -half_side, 0);
    ```
    ```c++
    auto segment2 = makeLine(bot_left, bot_right, step_size);
    auto segment3 = makeLine(bot_right, top_right, step_size);
    auto segment4 = makeLine(top_right, top_left, step_size);
    ```
    ```c++
    path.insert(path.end(), segment2.begin(), segment2.end());
    path.insert(path.end(), segment3.begin(), segment3.end());
    path.insert(path.end(), segment4.begin(), segment4.end());
    ```

 * Make a Descartes "Cartesian" point with some kind of constraints,

    ```c++
    descartes_core::TrajectoryPtPtr pt = makeTolerancedCartesianPoint(ref * point);
    ```

 * Specific point constructor here.
   
    ```c++
    return TrajectoryPtPtr( new AxialSymmetricPt(pose, M_PI/2.0, AxialSymmetricPt::Z_AXIS) );
    ```

<center>

| [< Prev](https://github.com/ros-industrial/industrial_training/wiki/Motion-Planning-CPP) | [Next >](https://github.com/ros-industrial/industrial_training/wiki/Introduction-to-Perceptiong) |
|:---  | ---:|

</center>