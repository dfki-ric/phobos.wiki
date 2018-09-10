> Phobos 1.0: Heightmaps have been moved to a development branch, as they were
> to inconsistent with the other model exports. They will be reintroduced in
> a future release.

The SMURF file format allows us to create extensive scenes including different
robots and environmental objects. Heightmaps are an important part of a scene.
Currently, heightmaps are supported in phobos via the **Create Heightmap**
operator. Just select the image representing your heightmap and adjust the new
heightmaps name and level of detail (number of cuts). Consider that it is very
difficult to change the level of detail after import.

When exporting you can choose to export the heightmap as an image or mesh file.
The first option just copies the original image to its export location. With
the mesh option the current representation in Phobos is used to create the mesh
file.
