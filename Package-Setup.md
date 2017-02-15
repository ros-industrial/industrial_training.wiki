>In this exercise, we'll build our package dependencies and configure the package for the Eclipse IDE. 

***

## 1. Build Package Dependencies
In a terminal type:
```
cd ~/industrial_training/exercises/Perception-Driven_Manipulation/template_ws
catkin build --cmake-args -G 'CodeBlocks - Unix Makefiles'
```
## 2. Import Package into QT
In QT do the following:
```
File -> New -> Import ROS Project -> 
```

## 3. Open the Main Thread Source File
  In the project tab, navigate into the `[Source directory]/collision_avoidance_pick_and_place/src/nodes` directory and open the `pick_and_place_node.cpp` file


<center>

| [[< Prev|Inspect-the-%22pick_and_place_exercise%22-package]] | [[Next >|Bring-up-ROS-system-in-simulation-mode]] |
|:---  | ---:|