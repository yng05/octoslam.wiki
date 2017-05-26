### PLY Reader/Converter

**pc_reader_publisher**

Type: Node

Task: Emulates real point cloud publisher for growing map

Flow: 
* Read ply file
* Split up into 100 packages
* Load packages into topics
* Propagate packages through topics
* Send stop message when all ply file is sent
 
Input: Reads ply file by **pcl::io::loadPLYFile**

Output: 
* Type:Topic, Containing: **pcl::PointXYZ**, Name:pointcloud
* Type:Topic, Containing: **string**, Name:donemessage

**octree_creator**

Type: Node

Task: Listens the topics which contains packages of point cloud, add them into growing octomap and propagate the current octree for printing

Flow
* Listen point cloud topics
* Convert to octomap
* Grow octomap by adding new inputs
* Propagate current map when stop message received

Input: 
* Type:Topic, Containing: **pcl::PointXYZ**, Name:pointcloud
* Type:Topic, Containing: **string**, Name:donemessage

Output: 
* Type:Topic, Containing: **octomap_msgs::Octomap**, Name:octree

**mapper**

Type: Node

Task: Listens octomap topics and saves the received map as ".bt" file.

Flow:
* Listen topics carrying Octomap
* Convert them into octree
* Save as .bt file 

Input:
* Type:Topic, Containing: **octomap_msgs::Octomap**, Name:octree

Output
* Type: Binary terrain file, Containing: Final Map, Name:result_tree.bt

### PC Listener/Converter

**pc_listener_publisher**

Type: Node

Task: Gets the point cloud into the system

Flow: 
* Listen pointcloud topic
* Propagate packages through topics
* Track cease between incoming pointcloud packages and send done message after certain amount of time
 
Input: 
* Type:Topic, Containing: **pcl::PointXYZ**, Name:orb_slam/point_cloud

Output: 
* Type:Topic, Containing: **pcl::PointXYZ**, Name:pointcloud
* Type:Topic, Containing: **string**, Name:donemessage

**limitless_octree_creator**

Type: Node

Task: Listens the topics which contains point cloud,send the fragments to map projector and add pointclouds into the growing octomap and propagate the current octree for printing

Flow
* Listen point cloud topics
* Convert to octomap
* Publish current octomap
* Grow octomap by adding new inputs
* Propagate current map when stop message received

Input: 
* Type:Topic, Containing: **pcl::PointXYZ**, Name:pointcloud
* Type:Topic, Containing: **string**, Name:donemessage

Output: 
* Type:Topic, Containing: **octomap_msgs::Octomap**, Name:octree
* Type:Topic, Containing: **octomap_msgs::Octomap**, Name:octreeFrg


**mapper**

Type: Node

Task: Listens octomap topics and saves the received map as ".bt" file.

Flow:
* Listen topics carrying Octomap
* Convert them into octree
* Save as .bt file 

Input:
* Type:Topic, Containing: **octomap_msgs::Octomap**, Name:octree

Output
* Type: Binary terrain file, Containing: Final Map, Name:result_tree.bt

**map_projector**

Type: Node

Task: Listens octomap topics and publishes octomap converted to marker for RViz.

Flow:
* Listen topics carrying Octomap
* Convert octomap to marker
* Publish topics of marker

Input:
* Type:Topic, Containing: **octomap_msgs::Octomap**, Name:octree

Output
* Type:Topic, Containing: **visualization_msgs::Marker**, Name:visualization_marker

