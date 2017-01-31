There are two options for utilizing the ROS-Industrial training materials.  The first **recommended** option is to utilize a pre-configured virtual machine.  The second option is to install a native ubuntu machine with the required software.  The virtual machine approach is by far the easiest option and ensures the fewest build errors during training but is limited in it's ability to connect to certain hardware, particularly over USB (i.e. kinect-like devices).  For the perception training a .bag file is provided so that USB connection is not required for this training course. 

# Virtual Machine Configuration (**Recommended**)

The VM method is the most convenient method of utilizing the training materials.  If you run into any issues, see the following [[#Common_VM_Issues|section]] for hints on how to overcome common issues.
 1. [Download virtual box](https://www.virtualbox.org/wiki/Downloads)
 1. [Download ROS Kinetic training image](http://aeswiki.datasys.swri.edu/rositraining/Indigo-Devel-ACD%20PC%20Setup?action=AttachFile&do=get&target=ROS-I+Training+%28Kinetic%29.ova)
 1. Import image into virtual box using these[[https://www.virtualbox.org/manual/ch01.html#ovf|instructions]]
 1. Start virtual machine
 1. Log into virtual machine, user: '''ros-industrial''', pass: '''rosindustrial''' (no spaces or hyphens)


## Limitations of Virtual Box

The virtual box is limited both in hardware capability(due to VM limitations) and package installs (to save space).  Kinect based demos aren't possible due to USB limitations.  Additional packages may be installed after downloading the VM, see [[#ROS_Software_Installation|here]].   

## Common VM Issues

On most new systems, Virtual Box and VMs work out of the box.  The following is a list of issues others have encountered and solutions:
  * Virtualization must be enabled - Older systems do not have virtualization enabled (be default).  Virtualization must be enabled in the BIOS.  See [[http://www.sysprobs.com/disable-enable-virtualization-technology-bios|here]] for more information.

# PC Configuration (**NOT Recommended**)

An installation [shell script](https://github.com/AustinDeric/ros-industrial-env) is provided to run in Ubuntu Linux 16.04 (Xenial Xerus) LTS.  This script loads all the programs needed and configures the environment.

# Check Out the Code from GitHub 
Clone the industrial training repository into your home directory and build it:
`git clone -b kinetic-devel https://github.com/ros-industrial/industrial_training.git`
`cd industrial_training`

# Modify the ~/.bashrc
A training units bash file must be added to the  ~.bashrc file using the following:
`echo "source $HOME/industrial_training/training/.training_units.bash" >> ~/.bashrc`
`source ~/.bashrc`

NOTE: This addition assumes that the industrial training repo was cloned in the $HOME directory.  If you clones the repo in another directory, you will have to change the addition to the .bashrc file to reflect this different repository location

# Configuration Check 
The following is a quick check to ensure that the appropriate packages have been installed and the training unit bash add-ons correctly sourced.  Enter the following into the terminal:


# Switch to Session
{{{
training_unit 1.1
}}}
The terminal should show the following (or something very similar):
{{{

  Switching to UNIT 1.1 (work copy)

ros-industrial@ROS:~/industrial_training/training/work/1.1$ 
}}}
The training_unit command sets the current training unit (to 1.1 in this case) and changes into the appropriate directory.