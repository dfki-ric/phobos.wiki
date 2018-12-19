<!-- Fully checked on 19/12/18 -->

### Blender

[Blender](https://www.blender.org) is a feature-rich, mature open-source 3D
modelling and animation software that comes with an extensive and flexible
Python scripting API. Using this API, it is possible to script almost any
feature available from the GUI, thus allowing to automate repetitive tasks or
simplify complex editing procedures.

Phobos is built upon a set of scripts which were originally created to use the
power of Blender for modelling MARS scenes, i.e. the original scene format used
in the MARS simulation. With the decision to switch our kinematics
representation to URDF and embed it in a new hierarchical format to store all
other relevant information, we also decided to harness the power of Blender and
create a fully-fledged add-on with its own GUI for Blender.

### Phobos and git

Although Phobos does not directly present git powers to everyone using it,
Phobos provides many useful features that make it a git winning tool. If you
put the export folder of your Phobos Blender model under git surveillance, you can
make use of these things amongst others:

- diffing different export versions (URDF, SDF, SMURF) against each other
- use branches for different configurations
- edit the README.md from within Blender

> **Warning**: Blender files are binary and thus cannot be diffed by git. It
> has been good practice to keep the blender file in the master branch (growing
> on and on) and only switching to different export branches to have the
> different model versions ready to checkout.

### Phobos and MARS

Phobos was originally developed to create models for MARS, a realtime physics
simulation that has been developed at the German Research Center for Artificial
Intelligence's Robotics Innovation Center (DFKI-RIC) in Bremen in collaboration
with the University of Bremen. It uses the [Open Dynamics Engine
(ODE)](http://www.ode.org/) to calculate rigid body physics and [OpenSceneGraph
(OSG)](http://www.openscenegraph.org/) for visualization. MARS is very easily
extendable through its plugin architecture and can be used within other
applications, as it is by the [Rock robotics framework](http://rock-robotics.org/).

MARS is open-source and has its own [repository](https://github.com/rock-simulation/mars) on GitHub.

MARS is compatible with two different representations of robot models: its
classic _MARS scene_ and the newly-developed **S**upplementable **M**ostly
**U**niversal **R**obot **F**ormat (_SMURF_). While MARS scene files (as
described in the MARS documentation) are still valid and will still be
compatible, the future development of MARS will focus on _SMURF_ as its
preferred format and thus Phobos is being developed partly for editing of
_SMURF_-models. For this reason, no future feature implementations related to
MARS scenes are planned. However, a lot of the functionality provided by Phobos
(such as batch-editing) can be used for editing old blender files of MARS
scenes as well.

### Phobos and URDF

[URDF](http://wiki.ros.org/urdf) (the **U**nified **R**obot **D**escription
**F**ormat) enjoys some wide acceptance in the robotics community. It is
a rather basic format, that has its own flaws, but is supported my most
frameworks for robotic applications. As such, it is deeply connected to Phobos,
which acts as an editor for URDF models. Phobos fulfills this job to a high
level, allowing the user to import, edit and export models, that are Git
compatible and intuitive. However, there are more useful features, which will
be available only when using other formats (such as [SMURF](#phobos-and-smurf)
and [SDF](#phobos-and-sdf)).

### Phobos and SMURF

The SMURF format uses URDF at its heart for defining the kinematic
model of a robot. URDF was created in the ROS world and contains only
sparse information beyond the "mechanical skeleton" of a robot. Thus, the SMURF
format encompasses additional files adding all information that is needed by
MARS and in fact any custom-defined data one wants to assign to arbitrary parts
of the robot. Thus, Phobos is designed to assist the user in building a viable
URDF robot model in Blender and annotate all additional information in SMURF
which allows the simulation of the robot in MARS or any custom-tailored tools.

### Phobos and SDF

Since release 1.0 Phobos is able to import, edit and export [SDF](http://sdformat.org/) models.
SDF is developed as part of the simulation suite
[Gazebo](http://gazebosim.org/), which is widely used for robotic applications
in the ROS world. It is an advanced format, that contains many additional
features and custom scripts, that have reached a complexity, Phobos can not
(yet) deal with. For the moment, basic models and most of the common
functionality (links, visuals, collisions, sensors, inertias etc.) is
implemented. More can be included if there is sufficient interest from
the community to support further development.
