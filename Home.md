Welcome to the Octoslam wiki!

# What is Octoslam?

Octoslam is a ROS package which converts ply files to bt files in other words, it creates octomap files out of point clouds.

# How does it work generally?

There are three main modules of Octoslam listed below

### Point Cloud Reader/Publisher
Current prototype reads ply files under the resources folder and split it into small packages.Then it starts publishing topics which carry splitted point cloud. This module of octoslam serves to emulate any package which creates point cloud by fetching data from a camera or so and publishes it every time a new area of map is created.

### Octree Creator
This module of Octoslam, listens the packages which contains point cloud and accumulate every piece that acquired in a octree. Every time it gets the stop message from publisher, it publish another topic which contains accumulated octree -aka current map-.

### Mapper
Mapper simply listens the topics carrying octree files and prints bt file out of listened octrees to be projected in Octovis.

You can find the implementation details of the octoslam's main modules in related pages by same name

# Why do we use OctoMap?
OctoMap Probabilistic Mapping Framework offers lucrative solutions and approaches for robotic applications and navigation on the fields of probabilistic representation, modeling of unmapped areas and efficency with following features, sub-frameworks and approaches:

* Octrees
* Probabilistic Sensor Fusion
* Multi-resolution Queries
* Octree Map Compression
* Maps with rich information
* Octree Hierarchies 

You can find the details of the OctoMap Probabilistic Mapping Framework in the page _**Why Octomap**_


