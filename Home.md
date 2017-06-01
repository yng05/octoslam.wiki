Welcome to the Octoslam wiki!

# What is Octoslam?

Octoslam is a ROS package to convert point clouds to octomap.

# How does it work generally?
<a href="https://ibb.co/jgZw5v"><img src="https://thumb.ibb.co/jgZw5v/Octoslam.jpg" alt="Octoslam" border="0" /></a>

### Point Cloud Reader/Publisher
Reads ply files under the resources folder and split it into small packages.Then it starts publishing topics which carry splitted point cloud. This module of octoslam serves to emulate any package which creates point cloud by fetching data from a camera or so and publishes it every time a new area of map is created.

### Point Cloud Listener Publisher.
Listens and transmits point cloud topics.

### Octree Creator
This module of Octoslam, listens the packages which contains point cloud and accumulate every piece that acquired in a octree. Every time it gets the stop message from publisher, it publish another topic which contains accumulated octree -aka current map-.

### Limitless Octree Creator
This module -like octree creator- listens the point cloud packages and accumulates converted point clouds in the octree to post it for printing. As a difference, limitless octree creator transmits fragments of octrees after convert them from point cloud to Map Projector.

### Mapper
Mapper simply listens the topics carrying octree files and prints bt file out of listened octrees to be projected in Octovis.

### Map Projector
Map projector listens the topics carrying octree, converts them to Marker form which can be listened and visualized by RViz and publishes for real time growing map visualization.

# Why do we use OctoMap?
OctoMap Probabilistic Mapping Framework offers lucrative solutions and approaches for robotic applications and navigation on the fields of probabilistic representation, modeling of unmapped areas and efficency with following features, sub-frameworks and approaches:

* Octrees
* Probabilistic Sensor Fusion
* Multi-resolution Queries
* Octree Map Compression
* Maps with rich information
* Octree Hierarchies 

You can find the details of the OctoMap Probabilistic Mapping Framework in the page _**Why Octomap**_


