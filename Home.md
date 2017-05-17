**Welcome to the Phobos Wiki!**

Phobos is an open-source add-on for Blender which simplifies creating and editing robot models and environments to be used in different simulation frameworks  (such as the [MARS simulation](https://github.com/rock-simulation/MARS)). Specifically, Phobos allows the user to create URDF files as well as _SMURF_ robot descriptions in a visual, interactive user interface, providing a number of import and export options. See the list of **TODOL**[supported formats](Formats).

Check out the Phobos [milestones](https://github.com/rock-simulation/phobos/milestones) if you're interested in its further development **TODO update milestones**. We try to keep them up to date, but there may always be short-term changes. Currently we mainly develop Phobos to fit our own project needs, which sometimes arise on short notice.

If you would like to contribute to Phobos, you can start by checking out which [issues](https://github.com/rock-simulation/phobos/issues) we work on at the moment. You can also have a look at our [code documentation](http://rock-simulation.github.io/phobos/) **TODO is it up to date?**.

This documentation is still far from extensive. There are probably a lot of difficulties for Blender beginners that we have overlooked and there are certainly features in Phobos that we have not covered at all or at least not comprehensively enough. We therefore appreciate if you contact us about issues you have with Phobos. Either the documentation might not be sufficient or you have stumbled upon a bug - both cases are something we would like to know.

## Next steps
 * [Install Phobos](Installation)**TODOL**
 * [Read the introduction to Phobos, MARS, SMURF and Blender](Introduction)**TODOL**
 * [Watch the video tutorial](Video Tutorial)**TODOL**
 * [Read the walkthrough on how to build a robot](Modeling%20Walkthrough)**TODOL**
 * Looking for something specific? Check the page index on the right side.
 * Having issues? Check the [troubleshooting section](Troubleshooting).**TODOL**

## Overview <a name="overview"></a>

Creating adequate simulation models of a robot is a difficult task that especially in the world of open-source and research oftentimes comes down to editing complex custom data (XML) files manually. This is not only error-prone and slow, it also forces the robotics researcher or enthusiast to give up any visual context and painstakingly re-iterate construction using a text editor. While there are some remedies for this problem such as macro languages (e.g. XACRO) for robot definition or plugins for CAD-software allowing to export the structure of a robot, none of these allow the user to intuitively create robot models from scratch or customize the models used for construction for use in simulation with ease. This is a gap that Phobos is supposed to fill and we hope that many users out there will find it useful for their needs.

## Phobos, MARS and SMURF

Phobos was developed to create models for MARS, a realtime physics simulation that has been developed at the German Research Center for Artificial Intelligence's Robotics Innovation Center (DFKI-RIC) in Bremen in collaboration with the University of Bremen. It uses the [Open Dynamics Engine (ODE)](http://www.ode.org/) to calculate rigid body physics and [OpenSceneGraph (OSG)](http://www.openscenegraph.org/) for visualization. MARS is very easily extendable through its plugin architecture and can be used within other applications, as it is by the [Rock robotics framework](http://rock-robotics.org/).

MARS is open-source and has its own [repository](https://github.com/rock-simulation/mars) on GitHub.

MARS is compatible with two different representations of robot models: its classic _MARS scene_ and the newly-developed **S**upplementable **M**ostly **U**niversal **R**obot **F**ormat (_SMURF_). While MARS scene files (as described in the MARS documentation) are still valid and will still be compatible, the future development of MARS will focus on _SMURF_ as its preferred format and thus Phobos is being developed mainly for editing of _SMURF_-models. For this reason, no future feature implementations related to MARS scenes are planned. However, a lot of the functionality provided by Phobos (such as batch-editing) can be used for editing old blender files of MARS scenes as well.

## URDF

The SMURF format uses at its heart [URDF](http://wiki.ros.org/urdf) (the **U**nified **R**obot **D**escription **F**ormat) for defining the kinematic model of a robot. This format was created in the ROS world and contains only sparse information beyond the "mechanical skeleton" of a robot. Thus, the SMURF format encompasses additional files adding all information that is needed by MARS and in fact any custom-defined data one wants to assign to arbitrary parts of the robot. Thus, Phobos is designed to assist the user in building a viable URDF robot model in Blender and annotate all additional information in SMURF which allows the simulation of the robot in MARS or any custom-tailored tools.

Notably, as URDF serves as the format for kinematic data, it is entirely possible to use Phobos for creating and editing only URDF and ignore the additional functionality provided by _SMURF_. We therefore hope that many people working with ROS will find Phobos interesting as well.

## Blender

[Blender](https://www.blender.org) is a feature-rich, mature open-source 3D modelling and animation software that comes with an extensive and flexible Python scripting API. Using this API, it is possible to script almost any feature available from the GUI, thus allowing to automate repetitive tasks or simplify complex editing procedures.

Phobos is built upon a set of scripts which were originally created to use the power of Blender for modelling MARS scenes, i.e. the original scene format used in the MARS simulation. With the decision to switch our kinematics representation to URDF and embed it in a new hierarchical format to store all other relevant information, we also decided to harness the power of Blender and create a fully-fledged add-on with its own GUI for Blender.
