# Advanced Modelling

## Sharing meshes among multiple objects

Blender allows to share one mesh among multiple objects. Using Phobos' *share meshes* operator, you can select multiple visual and/or collision objects and set them to share the mesh of the active object, additionally offering to enter a custom name for that shared mesh. Using this functionality will lead to smaller Blender files, quicker export (as Phobos only exports a shared mesh once), leaner robot models and thus better simulation performance in MARS. It also makes sure that if the mesh of a specific part of the robot is modified, the meshes of identical parts get updated as well.
It is possible to undo sharing meshes using the *Undo share meshes* operator. This will delink all selected meshes and delete the respective tags from the objects, while every object will retain a copy of the previously shared mesh.
