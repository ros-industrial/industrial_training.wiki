#pragma section-numbers on

## Funky table formatting is used just so we can explicitly set text properties without modifying the style's CSS sheet
##   - Default H1 heading includes too much whitespace between lines to do a clean title/subtitle
##   - Default style specifies border in both rowstyle and cellstyle, so we have to negate both.
||<tablestyle="width:100%;" rowstyle="border:none" style="font-size:250%; padding:0; border:none">'''Indigo-Devel PC Setup'''||
||<rowstyle="border:none"style="border:none"> ||


-----

== Contact ==

Please email Christina Gomez with questions, changes, or suggestions for this page: cgomez@swri.org

== System Options ==

There are two options for utilizing the ROS-Industrial training materials.  The first ('''highly recommended''') option is to utilize a pre-configured virtual machine.  The second option is to install a native ubuntu machine with the required software.  The virtual machine approach is by far the easiest option and ensures the fewest build errors during training but is limited in it's ability to connect to certain hardware, particularly over USB (i.e. kinect-like devices).  For the perception training a .bag file is provided so that USB connection is not required for this training course. 

=== Virtual Machine Configuration (Recommended) ===

The VM method is the most convenient method of utilizing the training materials.  If you run into any issues, see the following [[#Common_VM_Issues|section]] for hints on how to overcome common issues.
 1. Download virtual box [[https://www.virtualbox.org/wiki/Downloads|here]]
 1. Download image [[attachment:Indigo%20PC%20Setup/ROS-I Training (Indigo-Devel) 64_v1.ova|here|&do=get]]
 1. Import image into virtual box using these[[https://www.virtualbox.org/manual/ch01.html#ovf|instructions]]
 1. Start virtual machine
 1. Log into virtual machine, user: '''ros-industrial''', pass: '''rosindustrial''' (no spaces or hyphens)
 1. Pull in the latest updates from the industrial training repository (from the terminal)
{{{
cd ~/industrial_training
git pull origin
git checkout indigo-devel
}}}

==== Limitations of Virtual Box ====

The virtual box is limited both in hardware capability(due to VM limitations) and package installs (to save space).  Kinect based demos aren't possible due to USB limitations.  Additional packages may be installed after downloading the VM, see [[#ROS_Software_Installation|here]].   

==== Common VM Issues ====

On most new systems, Virtual Box and VMs work out of the box.  The following is a list of issues others have encountered and solutions:
  * Virtualization must be enabled - Older systems do not have virtualization enabled (be default).  Virtualization must be enabled in the BIOS.  See [[http://www.sysprobs.com/disable-enable-virtualization-technology-bios|here]] for more information.
=== PC Configuration (NOT Recommended) ===

Ubuntu Linux 14.04 (Trusty Tahr) LTS

==== IDE ====

The following packages utilities or software packages will be utilized as part of the training course material, but are not explicitly ROS packages.
 1. Meld - Diff viewer: {{{sudo apt-get install meld}}}
 1. Gedit - Text editor(typically already installed): {{{sudo apt-get install gedit}}}
 1. Eclipse - Software IDE (optional): Follow installation instructions [[http://wiki.ros.org/IDEs#Installing_Eclipse|here]]
Once installed these software packages can be found by clicking on the ''Dash Home'' (icon at the top-left corner of the screen) and entering their name.  Once launched, it is helpful to ''lock'' the application to your launcher.  This is simply done by ''right-clicking'' the application icon on the left hand side of the screen and selecting ''lock to launcher''.  For more info, see [[https://help.ubuntu.com/community/UnityLaunchersAndDesktopFiles|here]]
==== ROS Software Installation ====

ROS-Indigo must be installed.  Follow the directions [[http://wiki.ros.org/indigo/Installation/Ubuntu|here]].  Be sure to install the {{{ros-indigo-desktop-full}}} version.

Once ROS-Indigo has been installed using the directions above, additional ROS packages must also be installed.  Run the following command:
{{{
sudo apt-get install ros-indigo-industrial-* ros-indigo-moveit-full ros-indigo-openni-* ros-indigo-rtt-ros-integration python-wstool
}}}

You can install in the order listed. If you are uncertain about whether a package is already installed, you can always ''sudo apt-get install'' it again. If it is already installed, you should see something like this:

{{{
Reading package lists... Done
Building dependency tree       
Reading state information... Done
<your package name here e.g., ros-indigo-desktop-full> is already the newest version.
}}}


==== Check Out the Code from GitHub ====

Clone the industrial training repository into your home directory and build it:
{{{
cd
git clone https://github.com/ros-industrial/industrial_training.git
cd industrial_training
git checkout indigo-devel
}}}


==== Modify the ~.bashrc ====

A training units bash file must be added to the  ~.bashrc file using the following:
{{{
echo "source $HOME/industrial_training/training/.training_units.bash" >> ~/.bashrc
source ~/.bashrc
}}}

NOTE: This addition assumes that the industrial training repo was cloned in the $HOME directory.  If you clones the repo in another directory, you will have to change the addition to the .bashrc file to reflect this different repository location

==== Configuration Check ====
The following is a quick check to ensure that the appropriate packages have been installed and the training unit bash add-ons correctly sourced.  Enter the following into the terminal:
{{{
training_unit 1.1
}}}
The terminal should show the following (or something very similar):
{{{

  Switching to UNIT 1.1 (work copy)

ros-industrial@ROS:~/industrial_training/training/work/1.1$ 
}}}
The training_unit command sets the current training unit (to 1.1 in this case) and changes into the appropriate directory.


== Explanation of File System Layout ==
To support the training exercises, the following filesystem layout has been created.  Please place all code and configuration files for your exercises into the appropriate spots in this layout:
{{{
~/industrial_training/training/
          
           ref/       (Completed exercises.  To use as reference, if you require help.)
               1.1/
               ...

           resources/    (supplemental package directory, contains common files for training exercises)
           
           }}}

||<tablestyle="width:100%; font-size:80%" rowstyle="border:none" style="border:none;text-align:right"> [[indigo/Exercises/0.1|Next >]] ||
