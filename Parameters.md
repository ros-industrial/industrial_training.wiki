>In this exercise, we will look at ROS Parameters for configuring nodes||

## 1. Motivation
By this point in these tutorials (or your career), you've probably typed the words `int main(int argc, char** argv)` more times than you can count. The arguments to `main` are the means by which a system outside scope and understanding of your program can configure your program to do a particular task. These are _command line parameters_.

The ROS ecosystem has an analogous system for configuring entire groups of nodes. It's a fancy key-value storage program that gets brought up as part of `roscore`. It's best used to pass configuration parameters to nodes individually (e.g. to identify which camera a node should subscribe to), but it can be used for much more complicated items.

## 2. Reference Example
[Understanding Parameters](http://www.ros.org/wiki/ROS/Tutorials/UnderstandingServicesParams#Using_rosparam)

## 3. Further Information and Resource
[Roscpp tutorial](http://www.ros.org/wiki/roscpp_tutorials/Tutorials/Parameters)

[Private Parameters](http://www.ros.org/wiki/roscpp_tutorials/Tutorials/AccessingPrivateNamesWithNodeHandle)

[Parameter Server](http://www.ros.org/wiki/Parameter%20Server)


## 4. Scan-N-Plan Application: Problem Statement
In previous exercises, we added a service with the following definition:
```
# request
string base_frame
---
# response
geometry_msgs/Pose pose
```

So far we haven't used the request field, `base_frame`, for anything. In this exercise we'll use ROS parameters to set this field. You will need to:

 1. Add a private node handle to the main method of the `myworkcell_node` in addition to the normal one.
 2. Use the private node handle to load the parameter `base_frame` and store it in a local string object.

   * If no parameter is provided, default to the parameter to `"world"`.

 3. When making the service call to the `vision_node`, use this parameter to fill out the `request::base_frame` field.
 4. Add a `<param>` tag to your launch file to initialize the new value.

## 5. Scan-N-Plan Application: Guidance

 1. Open up `myworkcell_node.cpp` for editing.

 2. Add a new `ros::NodeHandle` object to the `main` function, and make it private through its parameters. For more guidance, see the [ros wiki](http://www.ros.org/wiki/roscpp_tutorials/Tutorials/AccessingPrivateNamesWithNodeHandle) on this subject.

 ``` c++
 ros::NodeHandle private_node_handle ("~");
 ```

 3. Create a temporary string object, `std::string base_frame;`, and then use the private node handle's [API](http://docs.ros.org/indigo/api/roscpp/html/classros_1_1NodeHandle.html) to load the parameter `"base_frame"`.

 ``` c++
 private_node_handle.param<std::string>("base_frame", base_frame, "world"); // parameter name, string object reference, default value
 ```

 4. Add a parameter to your `myworkcell_node` "start" function that accepts the base_frame argument, and assign the value from the parameter into the service request. Make sure to update the `app.start` call in your `main()` routine to pass through the `base_frame` value you read from the parameter server:

 ``` c++
  void start(const std::string& base_frame)
  {
    ...
    srv.request.base_frame = base_frame;
    ROS_INFO_STREAM("Requesting pose in base frame: " << base_frame);
    ...
  }

  void main(...)
  {
    ...
    app.start(base_frame);
    ...
  }
 ```

 5. Update your `workcell.launch` file to set the `base_frame` parameter to the desired reference frame.  We'd like the `vision_node` to return the position of the target relative to the world frame, for motion-planning purposes.  Even though that's the default value, we'll specify it in the launch-file anyway:

 ``` xml
  <node name="myworkcell_core" pkg="myworkcell_core" type="myworkcell_node">
    <param name="base_frame" value="world"/>
  </node>
 ```

 6. Try it out by running the system.
 ```
  catkin build
  roslaunch myworkcell_support workcell.launch
  rosrun myworkcell_core myworkcell_node
  <Ctrl-C> to kill myworkcell_node

  rosparam set myworkcell_node/base_frame "test_frame"
  rosrun myworkcell_core myworkcell_node
    (observe message with new pose-request frame)
```

<center>

| [[< Prev|Launch-Files]] | [[Next >|Intro-to-URDF]] |
|:---  | ---:|

</center>