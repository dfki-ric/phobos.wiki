## Overview

While Phobos supports a number of file formats, not all similar formats are supported equally well. For instance, some might only be available for export but not for import.

### Meshes

Format | Extensions | Import | Export | Info
------ | ---------- | ------ | ------ | ------
Wavefront | .obj | x | x |
Binary Wavefront | .bobj | x |  | custom binary version of .obj, uses in MARS
STereoLithography | .stl | x | x | often the best option to export from CAD
COLLADA | .dae |  | x | **d**igital **a**ssets **e**xchange

### Robot Models

Format | Extensions | Import | Export | Info
------ | ---------- | ------ | ------ | ------
URDF | .urdf | x | x | XML format to describe robot kinematics
SMURF | .smurf |  | x | consists of URDF and YAML extensions
MARS scene | .scn/.scene | x |  | the original scene format of the MARS simulation
SDF | .sdf |  |  | SDF is planned to be supported in the future
<<<<<<< HEAD
=======
**TODO update list**
>>>>>>> phobosV1

### Scenes

Format | Extensions | Import | Export | Info
------ | ---------- | ------ | ------ | ------
SMURFs | .bobj | x |  | custom binary version of .obj, uses in MARS
MARS scene | .stl | x | x | often the best option to export from CAD **TODO Mars scene is stl?**
SDF | .sdf |  |  | SDF is planned to be supported in the future
