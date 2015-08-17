## Tutorials and Documentation

### Where do I get started?
We recommend first reading up on [Blender](Blender\ Basics) and then follow our [walkthrough of the modelling process](Modelling\ Walkthrough) with Phobos. You can read up on topics in depth when you're confronted with them along the way.

### Reading tutorials is sometimes difficult to follow, don't you guys have video tutorials?
We once created one only to find that it was outdated a month later since we were changing a lot of things both in the implementation and the user interface. We feel like Phobos 0.8 may be a good base to build video tutorials on, but this is still open to discussion. So unfortunately there won't be any videos for a while to come.


## ROS & Gazebo

### Can I use Phobos to edit existing URDF files?
In principle, yes. Phobos allows to import URDF files, modify the derived robot model and export URDF again. Currently (Phobos 0.7), this workflow is however not faithful to the original URDF, meaning that the URDF that gets exported will look very different from the imported one and some information such as custom Gazebo tags will be lost. Phobos was designed as an upstream tool that exports model data, but that imports URDF only as a means to base new models on existing templates.

We have started to implement features mitigating this issue, but we currently recommend using Phobos only if you intend to keep the .blend files describing your robot and make all modifications there.

### Can I create models for use with Gazebo?

Currently (Phobos 0.7) we are not supporting [SDF](http://sdformat.org) as an output format. We do however export URDF, which can be converted into SDF. We would like to add SDF export functionality later on - including the possibility to export entire scenes with multiple robots an environment -, and hope to get help from the community to make it happen sooner.


## Phobos Development

### Why are some properties of a robot represented in Blender's own structures and some are added as custom properties?
We use existing Blender data structures and interfaces where possible and try to only add what is missing. Mixing the two data representations in one model and software may seem cumbersome, but it allows us to make use of some of Blender's really useful features while not restraining ourselves in what we can add on top.
