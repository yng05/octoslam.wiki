This module of Octoslam, listens the packages which contains point cloud and accumulate every piece that acquired in a octree. Every time it gets the stop message from publisher, it publish another topic which contains accumulated octree -aka current map-.

Octree Creator's steps of process is listed below:

* Create a listener for PointCloud Topics
* Create a listener for Done Message
* Create an OcTree as global variable
* Every time a PointCloud package is recieved grow existed OcTree:

  1. Create a point3d which is consisted of x,y and z points of point data and add them to OcTree for each point on the received PointCloud package

* Every time a Done Message is received publish the current OcTree
 
