## 1. Kinect Sensor Example
This task will step you through the process of connecting to and displaying kinect data.

[Download the bag file.](http://aeswiki.datasys.swri.edu/rositraining/indigo/Exercises/4.4?action=AttachFile&do=get&target=PointCloud_Training_Data_compressed.zip) It is ~250 MB in a compressed zip folder. Extract the file "!PointCloud_Training_Data_compressed.bag" from the zipped folder. Place the bag file in your home directory (~). Then decompress the file via terminal command: 
```
rosbag decompress ~/PointCloud_Training_Data_compressed.bag
```
The new !PointCloud_Training_Data_compressed.bag should be ~1.3 GB large. 

## 2. Launch Point Cloud generating nodes
If using virtual machine, or otherwise don't have access to hardware, you will have to play the provided bag of data.
```
    roscore
    rosbag play -l ~/PointCloud_Training_Data_compressed.bag
```

If using OpenNI (Kinect or Asus) device, launch openni driver nodes.
```
    roslaunch openni_launch openni.launch
```
## 3. Execute rviz
```
    rosrun rviz rviz
```
## 4. Set the frame
Set the fixed frame 
```
    click the text box next to the fixed frame label
    select any camera frame
```
If using bag file, set fixed frame to any existing frame (world_frame is the parent frame). If using hardware, set frame to to any existing camera frame (/camera_link). 
## 5. Add a point cloud
Add a point cloud 2 display item and set the desired topic. 
```
    Select ADD at the bottom of the Displays panel

    Select !PointCloud2

    Expand !PointCloud2, and select topic from topic drop down.
```
If using bag file, desired topic is /kinect/depth_registered/points. Hardware usually defaults to /camera/depth_registered/points.
## 6. Experiment with the various display for a point cloud
Note: If you are going to move on to exercise 4.5, you should save over the default Rviz config, or save your new configuration.


<center>

| [< Prev](https://github.com/ros-industrial/industrial_training/wiki/Descartes-Path-Planning) | [Next >](https://github.com/ros-industrial/industrial_training/wiki/Building-a-Perception-Pipeline) |
|:---  | ---:|

</center>
