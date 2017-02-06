## Motivation
 - Learn how to plan with STOMP through !MoveIt!.


## Information and Resources

- STOMP for [MoveIt!]( http://rosindustrial.org/news/2015/9/25/stomp-for-indigo-presentation-from-the-moveit-community-meeting-3-sept-2015)

- Plugins for [MoveIt!]( http://moveit.ros.org/documentation/plugins/)

## Objectives 
 * Integrate STOMP into !MoveIt! by changing and adding files to a **moveit_config** package.
 * We'll then generate STOMP plans from the [Rviz Motion Planning Plugin](http://docs.ros.org/hydro/api/moveit_ros_visualization/html/doc/tutorial.html)

## Prerequisites 
 * A **moveit_config** package created with the [ MoveIt! Setup Assistant ](http://docs.ros.org/hydro/api/moveit_setup_assistant/html/doc/tutorial.html)

## Steps
### Add STOMP

1.  Create a "*stomp_planning_pipeline.launch.xml*" file in the **launch** directory of your **moveit_config** package.  The file should contain the following:

 ``````
<launch>

  <!-- Stomp Plugin for MoveIt! -->
  <arg name="planning_plugin" value="stomp_moveit/StompPlannerManager" />

  <!-- The request adapters (plugins) ORDER MATTERS -->
  <arg name="planning_adapters" value="default_planner_request_adapters/FixWorkspaceBounds
                                       default_planner_request_adapters/FixStartStateBounds
                                       default_planner_request_adapters/FixStartStateCollision
                                       default_planner_request_adapters/FixStartStatePathConstraints" />

  <arg name="start_state_max_bounds_error" value="0.1" />

  <param name="planning_plugin" value="$(arg planning_plugin)" />
  <param name="request_adapters" value="$(arg planning_adapters)" />
  <param name="start_state_max_bounds_error" value="$(arg start_state_max_bounds_error)" />
  <rosparam command="load" file="$(find myworkcell_moveit_config)/config/stomp_config.yaml"/>

</launch>
 ``````
     
     **!!!** Take notice of the **stomp_planning.yaml** configuration file, this file must exists in moveit_config package.


1. Create the "*stomp_planning.yaml*" configuration file

  This file contains the parameters required by STOMP.  The parameters are specific to each ''planning group'' defined in   the SRDF file.  So if there are three planning groups "manipulator", 
  "manipulator_tool", and "manipulator_rail" then the configuration file defines a specific set of parameters for each  planning group:

 ```
stomp/manipulator_rail:
  group_name: manipulator_rail
  optimization:
    num_timesteps: 60
    num_iterations: 40
    num_iterations_after_valid: 0    
    num_rollouts: 20
    max_rollouts: 20 
    initialization_method: 1 #[1 : LINEAR_INTERPOLATION, 2 : CUBIC_POLYNOMIAL, 3 : MININUM_CONTROL_COST
    control_cost_weight: 0.0
  task:
    noise_generator:
      - class: stomp_moveit/NormalDistributionSampling
        stddev: [0.1, 1.0, 1.0, 0.4, 0.4, 0.1, 0.1]
    cost_functions:
      - class: stomp_moveit/CollisionCheck
        collision_penalty: 1.0
        cost_weight: 1.0
        kernel_window_percentage: 0.2
        longest_valid_joint_move: 0.05 
    noisy_filters:
      - class: stomp_moveit/JointLimits
        lock_start: True
        lock_goal: True
      - class: stomp_moveit/MultiTrajectoryVisualization
        line_width: 0.02
        rgb: [255, 255, 0]
        marker_array_topic: stomp_trajectories
        marker_namespace: noisy
    update_filters:
      - class: stomp_moveit/PolynomialSmoother
        poly_order: 6
      - class: stomp_moveit/TrajectoryVisualization
        line_width: 0.05
        rgb: [0, 191, 255]
        error_rgb: [255, 0, 0]
        publish_intermediate: True
        marker_topic: stomp_trajectory
        marker_namespace: optimized
stomp/manipulator:
  group_name: manipulator
  optimization:
    num_timesteps: 40
    num_iterations: 40
    num_iterations_after_valid: 0    
    num_rollouts: 10
    max_rollouts: 10 
    initialization_method: 1 #[1 : LINEAR_INTERPOLATION, 2 : CUBIC_POLYNOMIAL, 3 : MININUM_CONTROL_COST
    control_cost_weight: 0.0
  task:
    noise_generator:
      - class: stomp_moveit/NormalDistributionSampling
        stddev: [0.05, 0.4, 1.2, 0.4, 0.4, 0.1]
    cost_functions:
      - class: stomp_moveit/CollisionCheck 
        kernel_window_percentage: 0.2
        collision_penalty: 1.0
        cost_weight: 1.0
        longest_valid_joint_move: 0.05
    noisy_filters:
      - class: stomp_moveit/JointLimits
        lock_start: True
        lock_goal: True
      - class: stomp_moveit/MultiTrajectoryVisualization
        line_width: 0.04
        rgb: [255, 255, 0]
        marker_array_topic: stomp_trajectories
        marker_namespace: noisy
    update_filters:
      - class: stomp_moveit/PolynomialSmoother
        poly_order: 5
      - class: stomp_moveit/TrajectoryVisualization
        line_width: 0.02
        rgb: [0, 191, 255]
        error_rgb: [255, 0, 0]
        publish_intermediate: True
        marker_topic: stomp_trajectory
        marker_namespace: optimized    
 ``` 
    **!!!** *Save this file in the* **config** *directory of the moveit_config package*

1. Modify the **move_group.launch** file:
  Open the **move_group.launch** in the launch directory and change the ```pipeline``` parameter value to ```stomp``` as shown below:
  ```
       .
       .
       .
  <!-- move_group settings -->
  <arg name="allow_trajectory_execution" default="true"/>
  <arg name="fake_execution" default="false"/>
  <arg name="max_safe_path_cost" default="1"/>
  <arg name="jiggle_fraction" default="0.05" />
  <arg name="publish_monitored_planning_scene" default="true"/>

  <!-- Planning Functionality -->
  <include ns="move_group" file="$(find myworkcell_moveit_config)/launch/planning_pipeline.launch.xml">
    <arg name="pipeline" value="stomp" />
  </include>

       .
       .
       .
  ```
### Run MoveIt! with STOMP 
1.  In a sourced terminal, run the **demo.launch** file:
  ```
 roslaunch myworkcell_moveit_config demo.launch rviz:=false
  ```
1.  In another terminal, run the **moveit_rviz.launch** file:
  ```
roslaunch myworkcell_moveit_config moveit_rviz.launch
  ```

1.  In Rviz, select robot start and goal positions and plan:
  * In the "Motion Planning" panel, go to the "Planning" tab.
  * Click the "Select Start State" drop-down, select "mr_home" and click "Update"
  * Click the "Select Goal State" drop-down, select "mr_pose2" and click "Update"
  * Click the "Plan" button and watch the arm move past obstacles to reach the goal position. The blue line shows the tool path.
 

 

### Configure STOMP 