>In this exercise, we will create an XACRO file representing a simple robot workcell. This will demonstrate both URDF and XACRO elements.

***

## 1. Motivation
Writing URDFs that involve more than just a few elements can quickly become a pain. Your file gets huge and duplicate items in your workspace means copy-pasting a bunch of links and joints while having to change their names just slightly. It’s really easy to make a mistake that may, or may not, be caught at startup. 
It’d be nice if we could take some guidance from programming languages themselves: define a component once, then re-use it anywhere without excessive duplication. Functions and classes do that for programs, and XACRO macros do that for URDFs. XACRO has other cool features too, like a file include system (think #include), constant variables, math expression evaluation (e.g., say PI/2.0 instead of 1.57), and more. 

## 2. Reference Example

[Cleaning Up URDF with XACRO Tutorial](http://wiki.ros.org/urdf/Tutorials/Using%20Xacro%20to%20Clean%20Up%20a%20URDF%20File)

## 3. Further Information and Resources

[Xacro Extension Documentation](http://wiki.ros.org/xacro)

[Creating a URDF for an Industrial Robot](http://wiki.ros.org/Industrial/Tutorials/Create%20a%20URDF%20for%20an%20Industrial%20Robot)

## 4. Scan-N-Plan Application: Problem Statement
In the previous exercise we created a workcell consisting of only static geometry. In this exercise, we'll add a UR5 robot ''assembly'' using XACRO tools.

Specifically, you will need to:
 1. Convert the `*.urdf` file you created in the previous sample into a XACRO file with the `xacro` extension.
 2. Include a file containing the xacro-macro definition of a `UR5`
 3. Instantiate a `UR5` in your workspace and connect it to the ''table'' link.

## 5. Scan-N-Plan Application: Guidance
 1. Identify and rename the `*.urdf` file from the previous exercise to a file with a new extension `*.xacro`

 2. Bring in the `ur_description` package into your namespace. You have a few options:

    1. You can apt-get install it: `sudo apt-get install ros-kinetic-universal-robot`

        *This has not yet been released, but will work later...*

    1. You can clone it from [GitHub](https://github.com/ros-industrial/universal_robot) to your catkin workspace:

        `git clone https://github.com/ros-industrial/universal_robot.git`

    1. You can copy it from your `industrial_training/training/resources/universal_robot/` folder to your catkin workspace.

>It’s not uncommon for description packages to put each “module”, “part”, or “assembly” into its own file. In many cases, a package will also define extra files that define a complete cell with the given part so that we can easily visually inspect the result. The UR package defines such a file for the UR5 ([ur5_robot.urdf.xacro](https://github.com/ros-industrial/universal_robot/blob/indigo-devel/ur_description/urdf/ur5_robot.urdf.xacro)): It’s a great example for this module.

 3. Locate the xacro file that implements the UR5 macro and include it in your newly renamed xacro workcell file.

 ``` xml
 <xacro:include filename="$(find ur_description)/urdf/ur5.urdf.xacro" />
 ```

>If you explore the UR5 definition file, or just about any other file that defines a Xacro macro, you’ll find a lot of uses of ${prefix} in element names. Xacro evaluates anything inside a “${}” at run-time. It can do basic math, and it can look up variables that come to it via properties (ala-global variables) or macro parameters. Most macros will take a “prefix” parameter to allow a user to create multiple instances of said macro. It’s the mechanism by which we can make the eventual URDF element names unique, otherwise we’d get duplicate link names and URDF would complain.

>Macros in Xacro are just fancy wrappers around copy-paste. You make a macro and it gets turned into a chunk of links and joints. You still have to connect the rest of your world to that macro’s results. This means you have to look at the macro and see what the base link is and what the end link is. Hopefully your macro follows a standard, like the ROS-Industrial one, that says that base links are named “base_link” and the last link is called “tool0”.

 4. Instantiate an instance of this UR5 macro in your code. E.g.

    ``` xml
    <xacro:ur5_robot prefix="" joint_limited="true"/>
    ```

 5. Connect the UR5 `base_link` to your existing static geometry with a fixed link.

    ``` xml
    <joint name="table_to_robot" type="fixed">
      <parent link="table"/>
      <child link="base_link"/>
      <origin xyz="0 0 0" rpy="0 0 0"/>
    </joint>
    ```

>In case you’re curious, the second parameter to the UR5 macro, “joint_limited”, switches some of the robot’s joints from continuous (able to rotate forever) to merely revolute (has a joint limit). While in reality some of the UR5’s joints can rotate forever, it can make some path planners fail. Continuous motion also doesn’t play nice if your robot has any cables attached to it.

 6. Create a new `urdf.launch` file to load the URDF model and (optionally) display it in rviz:

    ``` xml
    <launch>
      <arg name="gui" default="true"/>
      <param name="robot_description" command="$(find xacro)/xacro --inorder '$(find myworkcell_support)/urdf/workcell.xacro'" />
      <node name="robot_state_publisher" pkg="robot_state_publisher" type="robot_state_publisher"/>
      <node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher">
        <param name="use_gui" value="$(arg gui)"/>
      </node>
      <node name="rviz" pkg="rviz" type="rviz" if="$(arg gui)"/>
    </launch>
    ```

 6. Check the updated URDF in RViz, using the launch file you just created:

    `roslaunch myworkcell_support urdf.launch`

    * Set the 'Fixed Frame' to 'base' and add the RobotModel and TF displays to the tree view on the left, to show the robot and some transforms.
    * Try moving the joint sliders to see the UR5 robot move.

  7. Add the newly-created urdf.launch file to the overall workcell.launch file:

     ``` xml
     <include file="$(find myworkcell_support)/launch/urdf.launch">
       <arg name="gui" value="false"/>
     </include>
     ```
<center>

| [< Prev](https://github.com/ros-industrial/industrial_training/wiki/Intro-to-URDF) | [Next >](https://github.com/ros-industrial/industrial_training/wiki/Coordinate-Transforms-using-TF) |
|:---  | ---:|

</center>