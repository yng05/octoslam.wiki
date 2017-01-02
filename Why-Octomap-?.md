OctoMap Probabilistic Mapping Framework offers lucrative solutions and approaches for robotic applications and navigation on the fields of probabilistic representation, modeling of unmapped areas and efficency with following features, sub-frameworks and approaches

### 1.Octrees
An octree is a hierarchical data structure consist of nodes having 8 sub-nodes for each from the root to the lowest nodes. It is used for spatial subdivison in 3D and each node represents the space contained in a cubic volume(aka. voxel).

The approach used by Octomap offers means of combining the compactness of octrees that use discrete labels with the updatability and flexibility of probabilistic modeling.

### 2.Probabilistic Sensor Fusion
3D measurments might get distorted by uncertain results. This error in the range measurment can be in the order of centimeters. In favor of creating an accurate model from such noisy measurments, these measurements have to to be fused into a robust estimate of the true state of the environment in course of applying an probabilistic approach.

Another upside of the probabilistic sensor fusion is the fact that it allows for the integration of data from multiple sensors and of multiple robots.

### 3.Multi-Resolution Queries
It is possible perform probabilistic updates only for the leaf nodes for Octomap map structure with integrated measurements. But inner nodes still can be used to enable multi-resolution queries since OctoMap works based on an hierarchical data structure.

### 4.Octree Map Compression
The map needs to be efficient with respect to access times but also with respect to memory consumption.Thus, having a compact model in memory is important in favor of mapping large environments, a robot keeping model in its main memory, and transmitting efficiently between multiple robots.

Octomap performs compression which is improved up to 44% by applying the combination of tree pruning and clamping update policy.

### 5. Maps with Rich Information
It is possible to extend Octree nodes in course of storing additional data to enrich the map representation. Voxels could, for example, store terrain information, environmental data such as the temperature, or color information.

### 6.Octree Hierarchies
Octomap has an extension which allows to exploit hierarchical dependencies in the environment. This extension maintains a collection of submaps in a tree-structure, where each node represents a
subspace of the environment. Advantages of this approach is listed below

* Independently maintained submaps with adaptable mapping parameters(eg. resolution).
* Independently manipulated submaps which allows developers or users to alter the map partially while rest remains static.
* Hierarchical dependencies of submaps which is possible to encode in the hierarchy.




