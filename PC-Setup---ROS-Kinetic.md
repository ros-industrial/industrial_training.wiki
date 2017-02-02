There are two options for utilizing the ROS-Industrial training materials.  The first **recommended** option is to utilize a pre-configured virtual machine.  The second option is to install a native Ubuntu machine with the required software.  The virtual machine approach is by far the easiest option and ensures the fewest build errors during training but is limited in its ability to connect to certain hardware, particularly over USB (i.e. kinect-like devices).  For the perception training a .bag file is provided so that USB connection is not required for this training course. 

# Virtual Machine Configuration (**Recommended**)
The VM method is the most convenient method of utilizing the training materials:
 1. [Download virtual box](https://www.virtualbox.org/wiki/Downloads)
 1. [Download ROS Kinetic training image](http://aeswiki.datasys.swri.edu/rositraining/Indigo-Devel-ACD%20PC%20Setup?action=AttachFile&do=get&target=ROS-I+Training+%28Kinetic%29.ova)
 1. [Import image into virtual box](https://www.virtualbox.org/manual/ch01.html#ovf)
 1. Start virtual machine
 1. Log into virtual machine, user: '''ros-industrial''', pass: '''rosindustrial''' (no spaces or hyphens)


## Limitations of Virtual Box
The Virtual Box is limited both in hardware capability(due to VM limitations) and package installs (to save space).  Kinect-based demos aren't possible due to USB limitations.   

## Common VM Issues
On most new systems, Virtual Box and VMs work out of the box.  The following is a list of issues others have encountered and solutions:
  * Virtualization must be enabled - Older systems do not have virtualization enabled (by default).  Virtualization must be enabled in the BIOS.  See <http://www.sysprobs.com/disable-enable-virtualization-technology-bios> for more information.

# PC Configuration (**NOT Recommended**)
An installation [shell script](https://github.com/AustinDeric/ros-industrial-env) is provided to run in Ubuntu Linux 16.04 (Xenial Xerus) LTS.  This script loads all the programs needed and configures the environment.

# Check Out the Code from GitHub 
Clone the industrial training repository into your home directory and build it:

`git clone -b kinetic-devel https://github.com/AustinDeric/industrial_training.git`

`cd industrial_training/training`

# Configuration Check 
The following is a quick check to ensure that the appropriate packages have been installed and the training unit bash add-ons correctly sourced.  Enter the following into the terminal:

`./.check_training_config.bash`