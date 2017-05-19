## General

### Where do I get started?
We recommend first reading up on **TODOL**[Blender](Blender%20Basics) and then follow our **TODOL**[walkthrough of the modelling process](Modelling%20Walkthrough) with Phobos. You can read up on topics in depth when you're confronted with them along the way.

### Reading tutorials is sometimes difficult to follow, don't you guys have video tutorials?
We once created one only to find that it was outdated a month later since we were changing a lot of things both in the implementation and the user interface. We feel like Phobos 0.8 may be a good base to build video tutorials on, but this is still open to discussion. So unfortunately there won't be any videos for a while to come **TODO update when video is finished**.

### Why Phobos?
Phobos is mainly developed as a tool accompanying the [MARS simulation](https://github.com/rock-simulation/mars) software. While 'MARS' itself is an acronym, Phobos was named after one of the moons of planet Mars, shamelessly exploiting the ambiguity of the name.

## Model Formats

### Why can't I import SMURF?
Currently, the only way to create SMURF models except for writing them by hand is Phobos. Thus, there should always be a Blender (.blend) file available from which a SMURF model was exported and there hasn't been a need yet for importing SMURF. If a collaborator gives you a SMURF model but you need to change essential features, you should really request changes in the original Blender model or get the .blend-file to modify it yourself. Note that Blender files are binary, thus there is no such thing as merging in tools such as git.

### Why is SDF not supported?
The original target application for models created with Phobos is the MARS simulation, not Gazebo. We would definitely like to support SDF, but have had other priorities for development. **TODO update when SDF works**

### Why didn't you guys simply use SDF instead of creating a new format?
SDF ist mostly used in Gazebo, while a number of tools and libraries out there use URDF for their kinematics definition. We wanted a format that contains URDF but is easily extensible and well-readable for humans, which YAML is much more than XML. From these considerations, SMURF was born.


## ROS & Gazebo

### Can I use Phobos to edit existing URDF files?
In principle, yes. Phobos allows to import URDF files, modify the derived robot model and export URDF again. Currently (Phobos 0.7) **TODO update soon**, this workflow is however not faithful to the original URDF, meaning that the URDF that gets exported will look very different from the imported one and some information such as custom Gazebo tags will be lost. Phobos was designed as an upstream tool that exports model data, but that imports URDF only as a means to base new models on existing templates.

We have started to implement features mitigating this issue, but we currently recommend using Phobos only if you intend to keep the .blend files describing your robot and make all modifications there.

### Can I create models for use with Gazebo?

Currently (Phobos 0.7) **TODO update soon**, we are not supporting [SDF](http://sdformat.org) as an output format. We do however export URDF, which can be converted into SDF. We would like to add SDF export functionality later on - including the possibility to export entire scenes with multiple robots and environment elements such as heightmaps or gravity - and hope to get help from the community to make it happen sooner.


## Phobos Development

### Why are some properties of a robot represented in Blender's own structures and some are added as custom properties?
We use existing Blender data structures and interfaces where possible and try to only add what is missing. Mixing the two data representations in one model and software may seem cumbersome, but it allows us to make use of some of Blender's really useful features while not restraining ourselves in what we can add on top.
