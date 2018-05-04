Visual and collision objects have defined geometric properties. Blender does not recognize different geometric shapes, as all objects simply contain mesh data to represent their shape, which is why Phobos additionally stores geometric data in a `geometry/type` tag for every object. The data of an object, such as its extent in x, y and z, are interpreted according to this geometry/type upon parsing of the model. The geometry types are:
  - box
  - sphere
  - cylinder
  - capsule (not supported by URDF)
  - mesh
