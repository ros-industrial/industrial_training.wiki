>In this exercise, we'll build our package dependencies and configure the package for the Eclipse IDE. 

## 1. Build package dependencies
```
cd ~/industrial_training/exercises/Perception-Driven_Manipulation/
catkin build --cmake-args -G 'CodeBlocks - Unix Makefiles'
```
## 2. Import package into QT
In QT do the following
```
File -> New -> Import ROS Project -> 
```

## 3. Open the main thread source file ==
  In the project tab, navigate into the `[Source directory]/collision_avoidance_pick_and_place/src/nodes` directory and open the `pick_and_place_node.cpp` file
