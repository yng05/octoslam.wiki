Following dependencies are used in Octoslam

* octomap_ros
* roscpp
* rospy
* std_msgs
* pcl_ros

After the package **_octoslam_** copied under the **_src_** folder in catkin workspace, nodes can be run with following commands in following order to process the package:

1. **Mapper** : rosrun octoslam mapper
1. **Octree Creator** : rosrun octoslam octree_creator
1. **Point Cloud Reader&Publisher** : rosrun octoslam pc_reader_publisher



 