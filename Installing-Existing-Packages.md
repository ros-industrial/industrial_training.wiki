## 1. Motivation
Many of the coolest and most useful capabilities of ROS already exist somewhere in its community. Often, stable resources exist as easily downloadable debian packages. Alternately, some resources are less tested or more "cutting edge" and have not reached a stable release state; you can still access many of these resources by downloading them from their repository (usually housed on Github). Getting these git packages takes a few more steps than the debian packages. In this module we will access both types of packages and install them on our system.

## 2. Reference Example
[apt-get usage](http://www.tecmint.com/useful-basic-commands-of-apt-get-and-apt-cache-for-package-management/)

## 3. Further Information and Resources
[Ubuntu apt-get How To](https://help.ubuntu.com/community/AptGet/Howto)

[Git Get Repo](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository)

[Git Clone Documentation](https://git-scm.com/docs/git-clone)

## 4. Scan-N-Plan Application: Problem Statement
We have a good installation of ROS, and we have an idea of some packages that exist in ROS that we would like to use within our program. We have found a package which is stable and has a debian package we can download. We've also found a less stable git package that we are interested in. Go out into the ROS world and download these packages!

 1. A certain message type exists which you want to use. The stable ROS package is called: calibration_msgs

 2. You are using an AR tag, but for testing purposes you would like a node to publish similar info : fake_ar_publisher

Your goal is to have access to both of these packages' resources within your package/workspace:

 1. calibration_msgs (using apt-get)

 2. fake_ar_publisher (from git)

## 5. Scan-N-Plan Application: Guidance

### 5.1 Install Package from apt Repository

1. Open a terminal window. Type roscd calibration_msgs.

 `roscd calibration_msgs`

 * This command changes the working directory to the directory of the ROS _calibration_msgs_ package.
 * You should see an error message `**No such package/stack 'calibration_msgs**' .
 * _This package is not installed on the system, so we will install it._

2. Type _apt-cache search ros-kinetic-calibration_.

 `apt-cache search ros-kinetic-calibration`

 * This is a tool for searching the titles and descriptions of all available packages for the term "ros-kinetic-calibration".
 * Among the packages listed is _ros-kinetic-calibration-msgs_. This will be the one we will install.

3. Type _apt-get install ros-kinetic-calibration-msgs_.

 `apt-get install ros-kinetic-calibration-msgs`

 * The program will say it cannot install the package, and suggests that we must run the program as root.
 * Try pressing the _TAB_ key while typing the package name.
  * The system will try to automatically complete the package name, if possible.
  * Frequent use of the TAB key will help speed up entry of many typed commands.

4. Type _sudo apt-get install ros-kinetic-calibration-msgs_.

 `sudo apt-get install ros-kinetic-calibration-msgs`

 * Note the use of the _sudo_ command to run a command with "root" (administrator) privileges.
 * Enter your password, and (if asked) confirm you wish to install the program.

5. Type _roscd calibration_msgs_ again.

 `roscd calibration_msgs`

 * This time, you will see the working directory change to _/opt/ros/kinetic/share/calibration_msgs_.

6. Type _sudo apt-get remove ros-kinetic-calibration-msgs_ to remove the package.

 `sudo apt-get remove ros-kinetic-calibration-msgs`

 * _Don't worry. We won't be needing this package for any future exercises, so it's safe to remove._

7. Type _cd ~_ to return to your home directory.

 `cd ~`

### 5.2 Download and Build a Package from Source

1. Identify the source repository for the desired package:
 1. Go to [github](http://github.com).
 2. Search for fake_ar_publisher.
 3. Click on this repository, and look to the right for the _Clone or Download_, then copy to clipboard.

2. Clone the _fake_ar_publisher_ [repository](https://github.com/geoffreychiou/fake_ar_publisher.git) into the _src_ directory.

 ```
cd src
git clone https://github.com/geoffreychiou/fake_ar_publisher.git
 ```

 * _Use Ctrl-Shift-V to paste within the terminal, or use your mouse to right-click and select paste_
 * _Git commands are outside of the scope of this class, but there are good tutorials available [here](https://help.github.com/articles/git-and-github-learning-resources/)_

3. From the workspace root directory (i.e. _catkin_ws_) build the workspace using _catkin build_

 ```
cd ~/catkin_ws
catkin build --cmake-args -G 'CodeBlocks - Unix Makefiles'
echo "source $HOME/catkin_ws/devel/setup.bash" >> $HOME/.bashrc
source devel/setup.bash
 ```

4. Once the build completes, explore the _build_ and _devel_ directories to see what files were created.

5. Run _rospack find fake_ar_publisher_ to verify the new packages are visible to ROS.

 `rospack find fake_ar_publisher`

  * _It's sometimes necessary to re-source devel/setup.bash when adding or changing packages_

<center>

| [< Prev](https://github.com/ros-industrial/industrial_training/wiki/Create-Catkin-Workspace) | [Next >](https://github.com/ros-industrial/industrial_training/wiki/Creating-a-ROS-Package-and-Node) |
|:---  | ---:|

</center>