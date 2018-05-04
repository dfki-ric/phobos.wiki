Visual objects of simulation models define how a model is represented visually. While it is possible to use primitive geometries objects, in most cases a robot's visual objects will contain meshes. Phobos allows both variants and also works with materials created for visual objects.

## Visual Objects

Visual objects have the *phobostype* `visual` and share the same set of possible [Geometries](Geometries) as collision objects.

## Materials

Phobos uses the materials assigned to an object by Blender to derive the materials displayed in simulation. Note that materials refers to visual materials for coloring, texturing and shading in computer graphics, not to physical materials a real robot is made of. In general, a visual object can either be colored or textured. To do either, the object first needs to have a material, which can be assigned on the right-hand toolbar:

![Create a new material](img/new_material.png)

A comprehensive explanation can be found in the [Blender Manual](https://docs.blender.org/manual/en/dev/render/blender_render/materials/assigning_a_material.html).

Blender provides many more options for materials for its render engine than can be used in real-time graphics of simulations. The options that Phobos uses and exports are:
  - Diffuse/Color
  - Specular/Color
  - Specular/Intensity
  - Specular/Hardness
  - Shading/Emit
  - Shading/Ambient
  - Transparency/Alpha

## Textures

Textures are images that are mapped on the polygons of a 3D mesh to assign various properties to these polygons. The best-known use case is the definition of diffuse color, i.e. the visible color an object shows when lighted in a 3D environment.

Textures are assigned similar as materials, so check out the [Blender Manual](https://docs.blender.org/manual/en/dev/render/blender_render/textures/assigning_a_texture.html) on how it works.

In order to specify just how an image is mapped onto a mesh, you have to *UV unwrap* the mesh. The idea is that the *XYZ* coordinates of the vertices that define a polygon in the 3D space of the mesh have to be mapped to the *UV* coordinates of the 2D space of a texture. This sounds complicated, but in most cases, a simple *projection* can be chosen. Only complex geometries demand for a more thorough treatment.

To learn how to UV-unwrap in Blender, read the [chapter in the Blender Manual](https://docs.blender.org/manual/en/dev/editors/uv_image/uv/editing/unwrapping/index.html).

Note that in order to see your models in textured mode, you have to change the [shading settings of the 3D viewport](https://docs.blender.org/manual/en/dev/editors/3dview/properties/shading.html).

## Exporting Textures

Not all [mesh formats](Formats#Meshes) support UV coordinates, among them the popular STL format. This does not mean that textures cannot be applied to STL meshes, but since the coordinates are undefined, the texture will simply be added to each surface and the result will likely be not very appealing.

In order for Phobos to export textures properly, the texture path has to be valid. In the texture settings of an object, it can be found in **Image/Source**.
