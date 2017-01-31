== Motivation ==
Learn how to plan with STOMP through !MoveIt!.

== Information and Resources ==
STOMP for !MoveIt!: http://rosindustrial.org/news/2015/9/25/stomp-for-indigo-presentation-from-the-moveit-community-meeting-3-sept-2015

Plugins for !MoveIt!: http://moveit.ros.org/documentation/plugins/

== Objectives ==
 * Integrate STOMP into !MoveIt! by changing and adding files to a '''moveit_config''' package.
 * We'll then generate STOMP plans from the [[http://docs.ros.org/hydro/api/moveit_ros_visualization/html/doc/tutorial.html|Rviz Motion Planning Plugin]]

== Prerequisites ==
 * A '''moveit_config''' package created with the [[ http://docs.ros.org/hydro/api/moveit_setup_assistant/html/doc/tutorial.html | MoveIt! Setup Assistant ]]
== Steps ==
=== Add STOMP ===
 1. Create a '''stomp_planning_pipeline.launch.xml''' file in the ''launch''  directory of your moveit_config package.  The file should contain the following:

{{{
<launch>

  <!-- Stomp Plugin for MoveIt! -->
  <arg name="planning_plugin" value="stomp_moveit_interface/StompPlannerManager" />

  <!-- The request adapters (plugins) ORDER MATTERS -->
  <arg name="planning_adapters" value="default_planner_request_adapters/FixWorkspaceBounds
                                       default_planner_request_adapters/FixStartStateBounds
                                       default_planner_request_adapters/FixStartStateCollision
                                       default_planner_request_adapters/FixStartStatePathConstraints" />

  <arg name="start_state_max_bounds_error" value="0.1" />

  <param name="planning_plugin" value="$(arg planning_plugin)" />
  <param name="request_adapters" value="$(arg planning_adapters)" />
  <param name="start_state_max_bounds_error" value="$(arg start_state_max_bounds_error)" />
  <rosparam command="load" file="$(find stomp_test_kr210_moveit_config)/config/stomp_planning.yaml"/>

</launch>
}}}
 {i} Take notice of the ''stomp_planning.yaml'' configuration file, this file must exists in moveit_config package.

 1. Create the '''stomp_planning.yaml''' configuration file
  This file contains the parameters required by STOMP.  The parameters are specific to each ''planning group'' defined in the SRDF file.  So if there are three planning groups "manipulator", 
  "manipulator_tool", and "manipulator_rail" then the configuration file will define a specific set of parameters for each planning group:
  

> stomp/manipulator:
>   group_name: manipulator
>   optimization:
>     num_timesteps: 20
>     num_iterations: 50
>     num_iterations_after_valid: 0    
>     num_rollouts: 10
>     max_rollouts: 100
>     initialization_method: 1 #[1 : LINEAR_INTERPOLATION, 2 : CUBIC_POLYNOMIAL, 3 : MININUM_CONTROL_COST
>     control_cost_weight: 0.0
>   task:
>     noise_generator:
>       - class: stomp_moveit/NormalDistributionSampling
>         stddev: [0.3, 1.0, 0.5, 0.4, 0.3, 0.3]
>     cost_functions:
>       - class: stomp_moveit/ObstacleDistanceGradient
>         max_distance: 0.2
>         cost_weight: 1.0
>         longest_valid_joint_move: 0.05 
>     noisy_filters:
>       - class: stomp_moveit/JointLimits
>         lock_start: True
>         lock_goal: True
>       - class: stomp_moveit/MultiTrajectoryVisualization
>         line_width: 0.02
>         rgb: [0, 255, 0]
>         marker_array_topic: stomp_trajectories_manipulator
>         marker_namespace: noisy
>     update_filters:
>       - class: stomp_moveit/ControlCostProjectionMatrix
>       - class: stomp_moveit/TrajectoryVisualization
>         line_width: 0.02
>         rgb: [191, 0, 255]
>         error_rgb: [255, 0, 0]
>         publish_intermediate: True
>         marker_topic: stomp_trajectory_manipulator
>         marker_namespace: optimized
> stomp/manipulator_rail:
>   group_name: manipulator_rail
>   optimization:
>     num_timesteps: 40
>     num_iterations: 40
>     num_iterations_after_valid: 0    
>     num_rollouts: 10
>     max_rollouts: 10 
>     initialization_method: 3 #[1 : LINEAR_INTERPOLATION, 2 : CUBIC_POLYNOMIAL, 3 : MININUM_CONTROL_COST
>     control_cost_weight: 0.0
>   task:
>     noise_generator:
>       - class: stomp_moveit/NormalDistributionSampling
>         stddev: [0.05, 0.4, 1.2, 0.4, 0.4, 0.1, 0.1]
>     cost_functions:
>       - class: stomp_moveit/CollisionCheck
>         collision_penalty: 1.0
>         cost_weight: 1.0
>         kernel_window_percentage: 0.2
>         longest_valid_joint_move: 0.05 
>     noisy_filters:
>       - class: stomp_moveit/JointLimits
>         lock_start: True
>         lock_goal: True
>       - class: stomp_moveit/MultiTrajectoryVisualization
>         line_width: 0.02
>         rgb: [255, 255, 0]
>         marker_array_topic: stomp_trajectories_manipulator_rail
>         marker_namespace: noisy
>     update_filters:
>       - class: stomp_moveit/TrajectoryVisualization
>         line_width: 0.05
>         rgb: [0, 191, 255]
>         error_rgb: [255, 0, 0]
>         publish_intermediate: True
>         marker_topic: stomp_trajectory_manipulator_rail
>         marker_namespace: optimized
> stomp/manipulator_tool:
>   group_name: manipulator_tool
>   optimization:
>     num_timesteps: 40
>     num_iterations: 40
>     num_iterations_after_valid: 0    
>     num_rollouts: 10
>     max_rollouts: 10 
>     initialization_method: 3 #[1 : LINEAR_INTERPOLATION, 2 : CUBIC_POLYNOMIAL, 3 : MININUM_CONTROL_COST
>     control_cost_weight: 0.0
>   task:
>     noise_generator:
>       - class: stomp_moveit/NormalDistributionSampling
>         stddev: [0.05, 0.4, 1.2, 0.4, 0.4, 0.1, 0.1]
>     cost_functions:
>       - class: stomp_moveit/CollisionCheck 
>         kernel_window_percentage: 0.2
>         collision_penalty: 1.0
>         cost_weight: 1.0
>         longest_valid_joint_move: 0.05 
>     noisy_filters:
>       - class: stomp_moveit/JointLimits
>         lock_start: True
>         lock_goal: True
>       - class: stomp_moveit/MultiTrajectoryVisualization
>         line_width: 0.04
>         rgb: [255, 255, 0]
>         marker_array_topic: stomp_trajectories_manipulator_tool
>         marker_namespace: noisy
>     update_filters:
>       - class: stomp_moveit/PolynomialSmoother
>         poly_order: 5
>       - class: stomp_moveit/TrajectoryVisualization
>         line_width: 0.02
>         rgb: [0, 191, 255]
>         error_rgb: [255, 0, 0]
>         publish_intermediate: True
>         marker_topic: stomp_trajectory_manipulator_tool
>         marker_namespace: optimized 
 
=== Run STOMP ===
=== Configure STOMP ===