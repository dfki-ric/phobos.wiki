## Model Optimization
There are many reasons to optimize models for the simulation. For example it is an improvement if many robots of the same type share the same meshes, especially for large simulations. There might be even more optimization potential in the future, but for now the only option is sharing the meshes.

### Sharing meshes among multiple objects

Blender allows to use the same mesh for multiple objects. For Phobos' visual and collision objects, this allows to export a mesh that occurs multiple times in the model only once, reducing the size of both the Blender file and the exported URDF/SMURF model, speeding up the export process and improving simulation performance. Linking meshes also makes sure that if the mesh of a specific part of the robot is modified, the meshes of identical parts get updated as well.

To re-use meshes, you can link one or multiple object(s) to another object by selecting them (select the object with the mesh to be used last, making it the *active object* in Blender) and hit **CTRL+L**. To unlink object data (meshes), hit **U**.

Meshes can also be selected for any visual or collision object from a list of meshes provided by Blender on the mesh tab of the object property panel on the right.
