Current prototype reads ply files under the resources folder and split it into small packages.Then it starts publishing topics which carry splitted point cloud. This module of octoslam serves to emulate any package which creates point cloud by fetching data from a camera or so and publishes it every time a new area of map is created.

PCRP's steps of process is listed below:

* Load the point cloud file with ".ply" extension into a PointCloud<PointXYZRGBNormal> array
* Read x,y and z values for each point on the cloud, stack them into a PointCloud<PointXYZ> array of 100
* Create a point cloud message variable containing packages of PointCloud and publish
* After all topics are published, publish a done message