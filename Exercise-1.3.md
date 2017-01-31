# Creating a ROS Package and Node
> In this exercise, we will create our own ROS package and node.

***

## Motivation
The basis of ROS communication is that multiple executables called nodes are running in an environment and communicating with each other in various ways. These nodes exist within a structure called a package. In this module we will create a node inside a newly created package.

## Reference Example
[Create a Package](http://www.ros.org/wiki/ROS/Tutorials/CreatingPackage) 

## Further Information and Resources
[Building Packages](http://www.ros.org/wiki/ROS/Tutorials/BuildingPackages)

[Understanding Nodes](http://www.ros.org/wiki/ROS/Tutorials/UnderstandingNodes)

## Scan-N-Plan Application: Problem Statement
We've installed ROS, created a workspace, and even built a few times. Now we want to create our own package and our own node to do what we want to do.

Your goal is to create your first ROS node:

 1. First you need to create a package inside your catkin workspace.

 2. Then you can write your own node

## Scan-N-Plan Application: Guidance

### Create a Package
1. cd into the catkin workspace src directory
 * _Remember that all packages should be created inside a workspace src directory_

 `cd ~/catkin_ws/src`

2. Use the ROS command to create a package called _myworkcell_core_ with a dependency on _roscpp_

 `catkin_create_pkg myworkcell_core roscpp`

 See [http://wiki.ros.org/ROS/Tutorials/CreatingPackage](http://wiki.ros.org/ROS/Tutorials/CreatingPackage) for the ROS command.

 * _this command creates a directory and required files for a new ROS package_
 * _the first argument is the name of the new ROS package_
 * _any further arguments are packages which the newly created package depends on._

3. There will now be a folder named _myworkcell_core_. Change into that folder and edit the _package.xml_ file. Edit the file and change the description, author, etc., as desired.

 ```
cd src
gedit package.xml
 ```

 > If you forget to add a dependency when creating a package, you can add additional dependencies in the _package.xml_ file.

### Create a Node

### Run a Node

#### Challenge