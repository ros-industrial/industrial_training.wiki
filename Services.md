>In this exercise, we will create a custom service by defining a .srv file. Then we will write server and client nodes to utilize this service.

***

## 1. Motivation
The first type of ROS communication that we explored was a one-way interaction called messages which are sent over channels called topics. Now we are going to explore a different communication type, which is a two-way interaction via a request from one node to another and a response from that node to the first. In this module we will create a service server (waits for request and comes up with response) and client (makes request for info then waits for response). 

## 2. Reference Example

[Create a Service Server/Client](http://wiki.ros.org/ROS/Tutorials/WritingServiceClient%28c%2B%2B%29)

## 3. Further Information and Resources

http://wiki.ros.org/ROS/Tutorials/CreatingMsgAndSrv

http://wiki.ros.org/ROS/Tutorials/UnderstandingServicesParams

http://wiki.ros.org/ROS/Tutorials/ExaminingServiceClient

## 4. Scan-N-Plan Application: Problem Statement
We now have a base ROS node which is subscribing to some information and we want to build on this node. In addition we want this node to serve as a sub-function to another "main" node. The original vision node will now be responsible for subscribing to the AR information and responding to requests from the main workcell node. 

Your goal is to create a more intricate system of nodes:

 1.	Update the vision node to include a service server

 2.	Create a new node which will eventually run the Scan-N-Plan App
   *  First, we'll create the new node (myworkcell_core) as a service client.  Later, we will expand from there 

## 5. Scan-N-Plan Application: Guidance

### 5.1 Create Service Definition

  1. Similar to the message file located in the fake_ar_publisher package, we need to create a service file. The following is a generic structure of a service file:

 ```
  #request
  ---
  #response
 ```

  2. Create a folder called `srv` inside your `myworkcell_core` package (at same level as the package's `src` folder)

 ```
  cd ~/catkin_ws/src/myworkcell_core
  mkdir srv
 ```
  
  3. Create a file (gedit or QT) called `LocalizePart.srv` inside the `srv` folder.

  4. Inside the file, define the service as outlined above with a request of type `string` named `base_frame` and a response of type `geometry_msgs/Pose` named `pose`:

 ```
  #request
  string base_frame
  ---
  #response
  geometry_msgs/Pose pose
 ```

  5. Edit the package's `CMakeLists.txt` to find the message_generation package:

 ``` cmake
find_package(catkin REQUIRED COMPONENTS
  roscpp
  fake_ar_publisher
  geometry_msgs
  message_generation
)
 ```

  6. Edit the `CMakeLists.txt` to generate services in the srv folder:

 ``` cmake
## Generate services in the 'srv' folder
add_service_files(
  FILES
  LocalizePart.srv
)
 ```

  7. Edit the `CMakeLists.txt` to enable generation of messages and services:

 ``` cmake
## Generate added messages and services with any dependencies listed here
generate_messages(
  DEPENDENCIES
  geometry_msgs
  std_msgs  # Or other packages containing msgs
)
 ```

  8. Edit the `CMakeLists.txt` to add a catkin dependency on message_runtime:

 ``` cmake
catkin_package(
#  INCLUDE_DIRS include
#  LIBRARIES myworkcell_node
  CATKIN_DEPENDS roscpp fake_ar_publisher message_runtime
#  DEPENDS system_lib
)
 ```

  9. Edit the `package.xml` file to add a build dependency on message_generation:

 ``` xml
<build_depend>message_generation</build_depend>
<build_depend>geometry_msgs</build_depend>
 ```

  10. Edit the `package.xml` file to add a run dependency on message_generation:

 ``` xml
<run_depend>message_runtime</run_depend>
<run_depend>geometry_msgs</run_depend>
 ```

  11. NOW! you have a service defined in you package and you can attempt to '''Build''' the code to generate the service:

   1. `cd` into your catkin workspace

   2. Run `catkin build` (or use Qt!)

### 5.2. Service Server

  1. '''Edit''' ''vision_node.cpp''; remember that the [ros wiki](http://wiki.ros.org/ROS/Tutorials/WritingServiceClient%28c%2B%2B%29) is a resource.

  1. Add the header for the service we just created

 ``` c++
  #include <myworkcell_core/LocalizePart.h>
 ```

  2. Create a ROS ServiceServer named server_

 ``` c++
  ros::ServiceServer server_;//lives inside of class
 ```

  2. Advertise your service

 ``` c++
  server_ = nh.advertiseService("localize_part", &Localizer::localizePart, this);
 ```

  3. Your service callback is named `localizePart`, create the empty boolean function with this name. Remember that your request and response types were created in the .srv file. The arguments to the boolean function are the request and response type with the structure `Package::ServiceName:Request` or `Package::ServiceName:Response`. 

 ``` c++
  bool localizePart(myworkcell_core::LocalizePart::Request& req,
                    myworkcell_core::LocalizePart::Response& res)
  {
    // Read last message
    fake_ar_publisher::ARMarkerConstPtr p = last_msg_;  
    if (!p) return false;

    res.pose = p->pose.pose;
    return true;
  }
 ```

  3. Your service callback is named `localizePart`, now write the code for the boolean function which will fill the response. The response is of type geometry_msgs/Pose, which is also contained in the message from the fake_ar_publisher. Take the information that you are currently subscribing to and put the Pose information into the service response. 

 ``` c++
  bool localizePart(myworkcell_core::LocalizePart::Request& req,
                    myworkcell_core::LocalizePart::Response& res)
  {
    // Read last message
    fake_ar_publisher::ARMarkerConstPtr p = last_msg_;  
    if (!p) return false;

    res.pose = p->pose.pose;
    return true;
  }
 ```

  3. You probably want to comment out the `ROS_INFO_STREAM` call in your `visionCallback`, to avoid cluttering the screen with useless info.

### 5.3. Service Client

  1. '''Create''' ''myworkcell_node.cpp''.

  1. Be sure to include the standard ros header as well as the service header:

 ``` c++
#include <ros/ros.h>
#include <myworkcell_core/LocalizePart.h>
 ```

  1. Create your main function (standard cpp main) and make sure to initialize your ROS node and create the node handle.

 ``` c++
  ros::init(argc, argv, "myworkcell_node");
  ros::NodeHandle nh;

  // Hello World
  ROS_INFO("Hello, World! ScanNPlan node has been initialized");

  //make sure at the end of main to spin
  ros::spin();
 ```

  1. We will be using a cpp class. The class will be called ScanNPlan. Create a skeleton of this class with a ScanNPlan constructor which takes in a ros nodehandle. Also be sure to have a private area for some internal/private variables.

 ``` c++
class ScanNPlan
{
public:
  ScanNPlan(ros::NodeHandle& nh)
  {

  }

private:
  // Planning components

};
 ```

  1. Within your new ScanNPlan class, create a void function (named `start`) with no arguments. This function will call the service from the client and it will print the response. The client should be created as a ROS ServiceClient which is a private member of the class. Additionally your constructor should initialize the client to subscribe to the service as the client. 

 ``` c++
class ScanNPlan
{
public:
  ScanNPlan(ros::NodeHandle& nh)
  {
    vision_client_ = nh.serviceClient<myworkcell_core::LocalizePart>("localize_part");
  }

  void start()
  {
    ROS_INFO("Attempting to localize part");
    // Localize the part
    myworkcell_core::LocalizePart srv;
    if (!vision_client_.call(srv))
    {
      ROS_ERROR("Could not localize part");
      return;
    }
    ROS_INFO_STREAM("part localized: " << srv.response);
  }

private:
  // Planning components
  ros::ServiceClient vision_client_;
};
 ```

  1. Now back in your main function, instantiate the ScanNPlan class as `app` and call the start function.
 
 ``` c++
  ScanNPlan app (nh);

  ros::Duration(.5).sleep();

  app.start();
 ```

### 5.4. Build Service Client and Server Nodes
  1. Edit the `CMakeLists.txt` to add CMake target dependencies to ensure services are generated before the executables.

 ``` cmake
## Add cmake target dependencies of the executable
## same as for the library above
add_dependencies(myworkcell_node ${${PROJECT_NAME}_EXPORTED_TARGETS} ${catkin_EXPORTED_TARGETS})
add_dependencies(vision_node ${${PROJECT_NAME}_EXPORTED_TARGETS} ${catkin_EXPORTED_TARGETS})
 ```

  1. Edit the `CMakeLists.txt` to add your myworkcell_node as an executable and link libraries to it.

 ``` cmake
## Declare a C++ executable
add_executable(vision_node src/vision_node.cpp)
add_executable(myworkcell_node src/myworkcell_node.cpp)

## Specify libraries to link a library or executable target against
target_link_libraries(vision_node ${catkin_LIBRARIES})
target_link_libraries(myworkcell_node ${catkin_LIBRARIES})
 ``` 

  5. '''Build''' the nodes:
   1. `cd` into your catkin workspace
   1. Run `catkin build` (or use Qt!)

### 5.5. Use New Service

  1. Enter each of these commands in their own terminal:

 ```
roscore
rosrun fake_ar_publisher fake_ar_publisher_node
rosrun myworkcell_core vision_node
rosrun myworkcell_core myworkcell_node
 ```

### 5.6. Terminal commands for services

 ```
rossrv show myworkcell_core/LocalizePart
 ```

<center>

| [< Prev](https://github.com/ros-industrial/industrial_training/wiki/Services) | [Next >](https://github.com/ros-industrial/industrial_training/wiki/Actions) |
|:---  | ---:|

</center>