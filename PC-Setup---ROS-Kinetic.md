There are two options for utilizing the ROS-Industrial training materials.  The first **recommended** option is to utilize a pre-configured virtual machine.  The second option is to install a native Ubuntu machine with the required software.  The virtual machine approach is by far the easiest option and ensures the fewest build errors during training but is limited in its ability to connect to certain hardware, particularly over USB (i.e. kinect-like devices).  For the perception training a .bag file is provided so that USB connection is not required for this training course. 

# Virtual Machine Configuration (**Recommended**)
The VM method is the most convenient method of utilizing the training materials:
 1. [Download virtual box](https://www.virtualbox.org/wiki/Downloads)
 1. [Download ROS Kinetic training VM](https://s3-us-west-2.amazonaws.com/ros-industrial-kinetic-vm/ROS-I%20Training%20%28Kinetic%29_v2.ova?response-content-disposition=attachment&X-Amz-Security-Token=AgoGb3JpZ2luEMH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLWVhc3QtMSKAAojWbvSIUfFqA5TCkVhqMApV6asE9Qo6F2GCuuyULpEz5jfCKDUysKodj%2F2v5rPA4VzqDamRBprE7zTQoGnftvtKEUxyLH8hHU9FCS%2BOEYSOr6hTpnhtx1FLXtr5vaY5cC7G%2BXenoBDQ5TJUQ8740XrXNU9AX0IP7D86bIzKaE3ukEjbEwhY9qZWj8KCDE%2FPMseqiLFVTtUgEEDnkG1JUCCKZnhyuicz8w1x3ILKwJpdICd4n4jmM8HsXBfEM6QB4qDhKIwFw7pUhqdk01QVmWhD2sLoWnhOferQ71kjR2Hh0kXDbUbM%2FqHqXjeLDabiq7i5Fx2siM8rJ3hNnqfQpo4qvQII9v%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc2MzAyMzY3MjciDNUIa1vtTyAnYYQjtCqRAoIAjNH%2FqZxmo75NkFaw%2B0qG9CqefTF2VRBwSRlXWNqLq2Nl%2F2KKiVGbKb8VQUElWdgAuktP0FBqcRcuFpfbqNP%2Fxf32Kw%2BNqOOk01HTtK7RXy0pYUuXBh2xbnUt2%2BQ4iHtA7pDJLAxIAYMNfNq4sLfzQcLc8AybpTmK%2BJ4Ri3I0jN0e%2F7XRCZndvnmOubwISk4Fp6LMcYk%2F2kdast%2Fa57P%2FCCLCop7x3s7gIVSb7OwOROq2Xn1hGk9ne1TN8wS2pPTOH31veQi9LLkg%2BogUtC9FZj%2FsphIsCVmid08S6GaT3NXOa3WwDDvix2LGmiLsoDDRY%2BoYEpVcfbiH9MuXM7%2FDQYIMNHB30%2F4yqNhsLFdnIDCp6dHJBQ%3D%3D&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20170605T003235Z&X-Amz-SignedHeaders=host&X-Amz-Expires=300&X-Amz-Credential=ASIAINPODOPZVUTRQXMA%2F20170605%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Signature=af3444d9b7fc2c8bfdbe928512b23b2b6869ac4f7874a080e1443345f7f6db1d)
 1. [Import image into virtual box](https://www.virtualbox.org/manual/ch01.html#ovf)
 1. Start virtual machine
 1. Log into virtual machine, user: ```ros-industrial```, pass: ```rosindustrial``` (no spaces or hyphens)

## Limitations of Virtual Box
The Virtual Box is limited both in hardware capability(due to VM limitations) and package installs (to save space).  Kinect-based demos aren't possible due to USB limitations.   

## Common VM Issues
On most new systems, Virtual Box and VMs work out of the box.  The following is a list of issues others have encountered and solutions:
  * Virtualization must be enabled - Older systems do not have virtualization enabled (by default).  Virtualization must be enabled in the BIOS.  See <http://www.sysprobs.com/disable-enable-virtualization-technology-bios> for more information.

# PC Configuration (**NOT Recommended**)
An installation [shell script](https://github.com/AustinDeric/ros-industrial-env) is provided to run in Ubuntu Linux 16.04 (Xenial Xerus) LTS.  This script loads all the programs needed and configures the environment.

# Configuration Check 
The following is a quick check to ensure that the appropriate packages have been installed and the the `industrial_training` git repository is current.  Enter the following into the terminal:

`~/industrial_training/.check_training_config.bash`