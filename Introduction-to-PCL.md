Place holder
[test](resources/table.pcd)
>In this exercise, we will experiment with the data generated from the asus xiton pro(kinect) sensor in order to become more familiar with its operation. We will query its various data streams and visualize the data in various ways under Rviz 

***

## 1. Kinect Sensor Example
>This task will step you through the process of connecting to and displaying kinect data.

Download the [PointCloud file](resources/table.pcd) and place the file in your home directory (~).

## 1. Launch Point Cloud Generating Nodes
If using virtual machine, or otherwise don't have access to hardware, you will have to play the data using the PointCloud file and pcl_ros package.

* Terminal 1:
  ```
  roscore
  ```
* Terminal 2:
  ```
  cd ~
  rosrun pcl_ros pcd_to_pointcloud table.pcd 0.1 _frame_id:=map cloud_pcd:=orig_cloud_pcd
  ```

If using OpenNI (Kinect or Asus) device, launch openni driver nodes. (Optional)

```
roslaunch openni_launch openni.launch
```

## 1. Execute rviz

```
rosrun rviz rviz
```

## 1. Add a Point Cloud
Add a **PointCloud2** display item and set the desired topic.

1. Select **Add** at the bottom of the Displays panel
1. Select **PointCloud2**
1. Expand **PointCloud2** in the display tree, and select a topic from topic drop down.
#### Hint:
* If using PointCloud file, the desired topic is */orig_cloud_pcd*.

## 1. Experiment with the Various Displays for a Point Cloud
Note: If you are going to move on to exercise 4.3, you should save over the default Rviz config, or save your new configuration.

<center>

| [< Prev](Descartes-Path-Planning) | [Next >](Building-a-Perception-Pipeline) |
|:---  | ---:|

</center>
