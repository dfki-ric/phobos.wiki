## Overview

While Phobos supports a number of file formats, not all similar formats are
supported equally well. For instance, some might only be available for export
but not for import.

### Meshes

Format            | Extensions | Import | Export | Info                                     |
------------------|------------|--------|--------|------------------------------------------|
Wavefront         | .obj       | x      | x      |                                          |
STereoLithography | .stl       | x      | x      | often the best option to export from CAD |
COLLADA           | .dae       |        | x      | **d**igital **a**ssets **e**xchange      |

> Note, that you can basically import any mesh file, that Blender can import.
> There are add-ons out there, which might help you with your specific format.
> The mesh formats above are listed mainly for their export functionality in
> the model export of Phobos.

### Robot Models

Format     | Extensions  | Import | Export | Info                                             |
-----------|-------------|--------|--------|--------------------------------------------------|
URDF       | .urdf       | x      | x      | XML format to describe robot kinematics          |
SMURF      | .smurf      |        | x      | consists of URDF and YAML extensions             |
MARS scene | .scn/.scene | x      |        | the original scene format of the MARS simulation |
SDF        | .sdf        | x      | x      | the main model format of the Gazebo simulation   |

> Phobos exports some more formats like SRDF, YAML, submechanisms etc. However,
> as these are not widely known or used, these are not listed here.

### Scenes

Format    | Extensions | Import | Export | Info                                                    |
----------|------------|--------|--------|---------------------------------------------------------|
SMURFs    | .smurfs    |        | x      | custom binary version of .obj, uses in MARS             |
SDF world | .sdf       |        |        | SDF world export/import is planned for a future release |
