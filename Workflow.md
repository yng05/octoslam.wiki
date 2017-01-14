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
