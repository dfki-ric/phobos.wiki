<!-- Fully checked on 26/02/2019 -->

# Exporting a robot model

Model data can be exported with Phobos in a number of [formats](File-format). The
most important being **URDF**, **SDF** and **SMURF**.

When finished with editing, you can export either the full model or specific
parts.

> Exporting only a subset of the model might lead to unexpected behaviour, as
> the model hierarchy needs to be considered.
<!--To make this easier, define [submodels](submodels).-->

If you want to export only the selected parts (instead of the whole model in
the Blender scene), check the *Selected only* box in the *Export* panel of
Phobos.

SMURF needs either SDF or URDF to represent the kinematic structure.
You can choose which one you want to include in the SMURF.

Make sure to check the options that you need, that is, whether or not the
meshes should be exported and if yes, in which format. It is not necessary to
export the meshes every time you export the robot. However, after changing the
mesh type (which is used to write the file names in the robot description
formats) you should definitely update the mesh files.

> Depending on what you choose, new options in the *Export* panel might show
> up. E.g. the *SDF* format will allow you to select the mesh type to
> link for the *SDF* model, another option would be the type of export pathes.

![Exporting a robot model.](img/export/exportmodel_basics.png) *Exporting
a robot to URDF, SDF at the same time. The small boxes below allow
special adjustments for the SDF and URDF export.*

> Make sure you check the logs for errors or warnings in your model! If you
> have the [model information](Model-Information) feature active, you can
> choose to display the error messages within Blender.

After the export is finished you can find the exported files in the specified
export folder. The formats are split into subfolders (such as
`exportfolder/smurf`, `exportfolder/sdf` or `exportfolder/urdf`) and the mesh formats are placed in
subfolders within the `exportfolder/meshes` directory.
 Also see [formats](File-format) for further information.

## Custom properties
Custom properties you might have defined as explained in [this](Structure-of-Robt-models#Custom-properties) section,
will be only exported to the SMURF file.
Depending on where they've been defined, they'll end up either in a category file or as annotation of already existing objects.

### URDF formatting and naming

A common use case for Phobos in the ROS world might be to import an existing
**URDF**, edit the model, and export it again. This works in principle, but you
will find that Phobos will make a number of changes to your URDF file, as it is
essentially digested upon import and created completely from scratch (i.e. from
the Blender scene) upon export. This means there may be some changes that you
don't want in your model. To name but two, visual and collision elements will
always be given a name and it might be that some joint axes are defined
explicitly which were previously defined implicitly via the orientation of the
joint.

However, this can be resolved by using a git maintained [export
directory](Phobos-habitat#phobos-and-git) and checking the changes in your
model before committing.

> XML-files exported since v2.0.0 will be sorted in such way that minimal unneccesary diffs are created.
> By sorting the XML- elements

Our standard use case is to create a robot in Blender and then export it in
**URDF**/**SDF**, thus using URDF/SDF mostly downstream from Blender. We have tried our
best to eliminate the inconsistencies, but presumably we are still not
finished. Please report any issues arising from using Phobos to edit existing
URDF/SDF files and we will try to take care of them.

### Object prefixes (URDF)

It is perfectly acceptable in **URDF** to give a link, a joint and a sensor all
the same name, `camera` for instance. **URDF** does not run into conflicts here
as objects of different types exist in their mutual exclusive type spaces. When
trying to represent all these objects in Blender, the obvious problem occurs
that suddenly several objects may be supposed to have the same name. Blender
quite creatively deals with this by attaching `.001` (and increasing) to the name of an object
whose designated name already existed when it is created.
To avoid such rather awkward names you should take care of naming everything properly yourself.

> For **SDF** unique names are crucial, as for all links and joints frames with the given names are published.
