### Octree Creator

This module of Octoslam, listens the packages which contains point cloud and accumulate every piece that acquired in a octree. Every time it gets the stop message from publisher, it publish another topic which contains accumulated octree -aka current map-.

Octree Creator's steps of process is listed below:

* Create a listener for PointCloud Topics
* Create a listener for Done Message
* Create an OcTree as global variable
* Every time a PointCloud package is recieved grow existed OcTree:

  1. Create a point3d which is consisted of x,y and z points of point data and add them to OcTree for each point on the received PointCloud package

* Every time a Done Message is received publish the current OcTree

### Limitless Octree Creator

This module -like octree creator- listens the point cloud packages and accumulates converted point clouds in the octree to post it for printing. As a difference, limitless octree creator transmits fragments of octrees after convert them from point cloud to Map Projector.

Limitless Octree Creator's steps of process is listed below:

* Create a listener for PointCloud Topics
* Create a listener for Done Message
* Create an OcTree as global variable
* Every time a PointCloud package is recieved 

  * Grow existed OcTree: Create a point3d which is consisted of x,y and z points of point data and add them to OcTree for each point on the received PointCloud package

  * Send the piece for real time visualization: Create a point3d which is consisted of x,y and z points of point data and save them into OcTree for each point on the received PointCloud package and publish octree fragment.

* Every time a Done Message is received publish the resulting OcTree
 
