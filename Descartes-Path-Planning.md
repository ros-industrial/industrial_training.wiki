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
     cp /home/ros-industrial/industrial_training/exercises/4.1/src/ur5_demo_descartes .
     ```

 2. Create a file called descartes_node.cpp in your core package's src/ folder.
 3. Paste the following code into the file.

     ```c++
     #include <ros/ros.h>
     #include "myworkcell_core/PlanCartesianPath.h"
       
     #include <ur5_demo_descartes/ur5_robot_model.h>
     #include <descartes_planner/dense_planner.h>
     #include <descartes_planner/sparse_planner.h>
     #include <descartes_trajectory/axial_symmetric_pt.h>
     #include <descartes_trajectory/joint_trajectory_pt.h>
     #include <descartes_utilities/ros_conversions.h>
     #include <eigen_conversions/eigen_msg.h>
        
     std::vector<double> getCurrentJointState(const std::string& topic)
     {
       sensor_msgs::JointStateConstPtr state = ros::topic::waitForMessage<sensor_msgs::JointState>(topic, ros::Duration(0.0));
       if (!state) throw std::runtime_error("Joint state message capture failed");
         return state->position;
     }
        
     EigenSTL::vector_Affine3d makeLine(const Eigen::Vector3d& start, const Eigen::Vector3d& stop, double ds)
     {
       EigenSTL::vector_Affine3d line;
          
       const Eigen::Vector3d travel = stop - start;
       const int steps = std::floor(travel.norm() / ds);
        
       // Linear interpolation
       for (int i = 0; i < steps; ++i)
       {
         double ratio = static_cast<float>(i) / steps;
         Eigen::Vector3d position = start + ratio * travel;
         Eigen::Affine3d tr;
         tr = Eigen::Translation3d(position);
         line.push_back( tr );
       }
        
       return line;
     }
        
     class CartesianPlanner
     {
     public:
       CartesianPlanner(ros::NodeHandle& nh)
       {
         // first init descartes
         if (!initDescartes())
           throw std::runtime_error("There was an issue initializing Descartes");
        
         // init services
         server_ = nh.advertiseService("plan_path", &CartesianPlanner::planPath, this);
       }
        
       bool initDescartes()
       {
         // Create a robot model
         model_ = boost::make_shared<ur5_demo_descartes::UR5RobotModel>();
            
         // Define the relevant "frames"
         const std::string robot_description = "robot_description";
         const std::string group_name = "manipulator";
         const std::string world_frame = "base_link"; // Frame in which tool poses are expressed
         const std::string tcp_frame = "tool0";
        
         // Using the desired frames, let's initialize Descartes
         if (!model_->initialize(robot_description, group_name, world_frame, tcp_frame))
         {
           ROS_WARN("Descartes RobotModel failed to initialize");
           return false;
         }
        
         if (!planner_.initialize(model_))
         {
           ROS_WARN("Descartes Planner failed to initialize");
           return false;
         }
         return true;
       }
        
       bool planPath(myworkcell_core::PlanCartesianPathRequest& req,
                     myworkcell_core::PlanCartesianPathResponse& res)
       {
         ROS_INFO("Recieved cartesian planning request");
      
         // Step 1: Generate path poses
         EigenSTL::vector_Affine3d tool_poses = makeToolPoses();
            
         // Step 2: Translate that path by the input reference pose and conver to "Descartes points"
         std::vector<descartes_core::TrajectoryPtPtr> path = makeDescartesTrajectorty(req.pose, tool_poses);
        
         // Step 3: Tell Descartes to start at the "current" robot position
         std::vector<double> start_joints = getCurrentJointState("joint_states");
         descartes_core::TrajectoryPtPtr pt (new descartes_trajectory::JointTrajectoryPt(start_joints));
         path.front() = pt;
        
         // Step 4: Plan with descartes
         if (!planner_.planPath(path))
         {
           return false;
         }
        
         std::vector<descartes_core::TrajectoryPtPtr> result;
         if (!planner_.getPath(result))
         {
           return false;
         }
        
         // Step 5: Conver the output trajectory into a ROS-formatted message
         res.trajectory.header.stamp = ros::Time::now();
         res.trajectory.header.frame_id = "world";
         res.trajectory.joint_names = getJointNames();
         descartes_utilities::toRosJointPoints(*model_, result, 1.0, res.trajectory.points);
         return true;
       }
        
       EigenSTL::vector_Affine3d makeToolPoses()
       {
         EigenSTL::vector_Affine3d path;
       
         // We assume that our path is centered at (0, 0, 0), so let's define the
         // corners of the AR marker
         const double side_length = 0.25; // All units are in meters (M)
         const double half_side = side_length / 2.0;
         const double step_size = 0.02;
        
         Eigen::Vector3d top_left (half_side, half_side, 0);
         Eigen::Vector3d bot_left (-half_side, half_side, 0);
        
         // Descartes requires you to guide it in how dense the points should be,
         // so you have to do your own "discretization".
         // NOTE that the makeLine function will create a sequence of points inclusive
         // of the start and exclusive of finish point, i.e. line = [start, stop)
            
         // TODO: Add the rest of the cartesian path
         auto segment1 = makeLine(top_left, bot_left, step_size);
       
         path.insert(path.end(), segment1.begin(), segment1.end());
        
         return path;
       }
        
       std::vector<descartes_core::TrajectoryPtPtr>
       makeDescartesTrajectorty(const geometry_msgs::Pose& reference,
                                const EigenSTL::vector_Affine3d& path)
       {
         std::vector<descartes_core::TrajectoryPtPtr> descartes_path; // return value
        
         Eigen::Affine3d ref;
         tf::poseMsgToEigen(reference, ref);
        
         for (auto& point : path)
         {
           // TODO: make a Descartes "cartesian" point with some kind of constraints
           descartes_core::TrajectoryPtPtr pt = makeTolerancedCartesianPoint(/* TODO: what pose? */);
           descartes_path.push_back(pt);
         }
         return descartes_path;
       }
        
       descartes_core::TrajectoryPtPtr makeTolerancedCartesianPoint(const Eigen::Affine3d& pose)
       {
         using namespace descartes_core;
         using namespace descartes_trajectory;
         return TrajectoryPtPtr( /* TODO: Specific point constructor here */ );
       }
        
       // HELPER
       std::vector<std::string> getJointNames()
       {
         std::vector<std::string> names;
         nh_.getParam("controller_joint_names", names);
         return names;
       }
        
        
       boost::shared_ptr<ur5_demo_descartes::UR5RobotModel> model_;
       descartes_planner::DensePlanner planner_;
       ros::ServiceServer server_;
       ros::NodeHandle nh_;
     };
        
     int main(int argc, char** argv)
     {
       ros::init(argc, argv, "descartes_node");
        
       ros::NodeHandle nh;
       CartesianPlanner planner (nh);
        
       ROS_INFO("Cartesian planning node starting");
       ros::spin();
     }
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
 5. Add a new executable for descartes_node.cpp in the core CMakeLists.txt.
     
     ```cmake
     add_executable(descartes_node src/descartes_node.cpp)
     add_dependencies(descartes_node ${${PROJECT_NAME}_EXPORTED_TARGETS} ${catkin_EXPORTED_TARGETS})
     target_link_libraries(descartes_node ${catkin_LIBRARIES})
     ```

 6. Search for the TODO commands in the Descartes node file and expand on those areas.

Hints:
 *	The path we define in makeToolPoses() is relative to some known reference point on the part you are working with. So a tool pose of (0, 0, 0) would be exactly at the reference point, and not at the origin of the world coordinate system.
 *	In makeDescartesTrajectorty(...) we need to convert the relative tool poses into world coordinates using the “ref” pose.
 *	In makeTolerancedCartesianPoint(...) consider the following documentation for specific implementations of common joint trajectory points:
◦	<http://docs.ros.org/indigo/api/descartes_trajectory/html/>

<center>

| [< Prev](https://github.com/ros-industrial/industrial_training/wiki/Motion-Planning-CPP) | [Next >](https://github.com/ros-industrial/industrial_training/wiki/Introduction-to-Perceptiong) |
|:---  | ---:|

</center>