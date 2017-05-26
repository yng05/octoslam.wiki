### Mapper
Mapper simply listens the topics carrying octree files and prints bt file out of listened octrees to be projected in Octovis.

Mapper's steps of process is listed below:

* Create a listener for OcTree messages
* Write every readed OcTree messages into OcTree
* Convert every OcTree to bt file and save

### Map Projector

Current Version of RViz is not suitable for listening octree data, however listening any incoming data real time is impossible with Octovis. Hence, points on the octree needs to be converted to markers for real time growing map presentation. map_projector is the module responsible of this conversion and publishing of converted points.