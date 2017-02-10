> In this exercise, we will create a ROS catkin workspace.

## 1. Motivation
Any ROS project begins with making a workspace. In this workspace, you will put all the things related to this particular project. In this module we will create the workspace where we will build the components of our Scan-N-Plan application.

## 2. Reference Example
Steps to creating a workspace: [Creating a Catkin Workspace](http://wiki.ros.org/catkin/Tutorials/create_a_workspace)

_Note: Many current examples on ros.org use the older-style `catkin_init_workspace` commands.  These are similar, but not directly interchangeable with the `catkin_tools` commands used in this course._

## 3. Further Information and Resources
Using a Catkin Workspace: [Using a Workspace](http://wiki.ros.org/catkin/Tutorials/using_a_workspace)

## 4. Scan-N-Plan Application: Problem Statement
We have a good installation of ROS, and we need to take the first step to setting up our particular application. Your goal is to create a workspace - a catkin workspace - for your application and its supplements.

## 5. Scan-N-Plan Application: Guidance

### 5.1. Create a New Git Branch

1. Work will be performed on the source files and we don't want to include them in the kinetic-devel branch. Therefore we will create a new branch for our training session. Also, this will allow us to revert to a correct version if we accidentally change the files. You may name this branch whatever you want.

 ```
cd ~/
git clone https://github.com/ros-industrial/industrial_training.git
cd industrial_training
git checkout -b kinetic-devel
 ```

### 5.2. Create a Catkin Workspace

1. Create the root workspace directory (we'll use `catkin_ws`)

 ```
cd ~/
mkdir --parents catkin_ws/src
cd catkin_ws
 ```

2. Initialize the catkin workspace

 `catkin init`

3. Build the workspace. This command may be issued anywhere under the workspace root-directory (i.e. `catkin_ws`).

 `catkin build --cmake-args -G 'CodeBlocks - Unix Makefiles'`

 * _The `catkin_ws` directory now contains additional directories (build, devel, logs) which can be deleted at any time. Re-run `catkin build` to re-create them._

4. Make the workspace visible to ROS. Source the setup file in the devel directory.

 `source devel/setup.bash`

 * _This file MUST be sourced for every new terminal._


<center>

| [[< Prev|ROS-Setup]] | [[Next >|Installing-Existing-Packages]] |
|:---  | ---:|

</center>