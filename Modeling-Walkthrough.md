## Overview

In this walkthrough we will take a look at how to build a complete robot model
with Phobos, all the way from creating the kinematic and visual layout, over
adding collision bodies and motors to finalize the model by adding sensors and
optimizing memory consumption. We will of course need a working
[installation](Installation) of Blender and Phobos. Also, if you are completely
new to Blender, make sure to have a look at the [Blender
Basics](Blender-Basics) so you don't get lost along the way.

Once you get the idea of how everything works with Blender and Phobos, you will
find that there are numerous approaches to putting together a robot. It depends
on what you start working from. If your intent is to model a non-existent robot
for use in simulation only, starting out with creating the visuals of it may be
reasonable, whereas if you're working with blueprints starting with the
kinematic skeleton may be the better way. Even more so, there is no necessity
for a visual robot representation, so if you only need a URDF for e.g. motion
planning and intend to work with simplified collision bodies only, you may
choose to entirely skip this step.

For the purpose of this walkthrough, we will however start with the visual
objects, as these usually are the most precise representation of an actual
robotic system and thus get all the dimensions right, especially in the case of
CAD data import.

We will walk you through the following steps of model editing:

- [Creating a Visual Robot Representation](#creating-a-visual-robot-representation)
- [Creating a Kinematic Skeleton](#creating-a-kinematic-skeleton)
- [Adding Collision Objects](#adding-collision-objects)
- [Defining Masses and Inertia](#defining-masses-and-inertia)
- [Specifying Motors](#specifying-motors)
- [Adding Sensors](#adding-sensors)
- [Adding Lights](#adding-lights)
- [Defining Groups and Kinematic Chains](#defining-groups-and-kinematic-chains)
- [Optimizing a Model](#optimizing-a-model)
- [Validating a Model](#validating-a-model)
- [Compiling Materials](#compiling-materials)

## Creating a Visual Robot Representation

### Building a Robot from Scratch

We will not cover working with Blender to create and arrange objects or even
editing meshes here, as there are plenty of tutorials and videos out there.
Essentially, what you want to build is a hierarchy of objects, parented to one
another in such a way that pairs of objects can be connected with joints to
represent the robot's kinematics later on. For this purpose, it is easiest to
build the robot in its *rest pose*, i.e. the way it will look like when all its
joints are at their origin position.

### Importing a Robot from CAD

One of the nice features of virtually all CAD software is that you can export
a part consisting of a number of smaller parts into an equal number of 3D
files, for instance STL. We can make use of this and import these files to put
together our robot. See [Importing from CAD](Import#cad).

### Finalizing visuals

For the purposes of this tutorial, we're going to use the example robot
distributed with Phobos:

![testwalker_import](img/tutorials/basicmodelling/testwalker_start.png)

Once we have our visuals, we have to let Phobos know that they are **visual**
objects by assigning the proper *phobostype*. Select all visual objects and run
`Set phobostype` from the Phobos toolbar, choosing **visual** as the type to be
assigned.

> **Important Note**: In most cases, it is a good idea to "finish" an operator
> by running another operation; hitting **A** (and thus executing the selection
> operator) will do the trick. The issue is that operators are continuously
> re-executed when you change a parameter or switch the object selected as
> active in Blender (in which case the previous changes of the executing
> operator will be un-done first).

Next, we have to specify the geometry types of the visual elements.
Unfortunately, Blender does not remember the "shape" of objects after their
creation - for Blender, a cube and a sphere are both merely mesh data residing
in a container called 'object'. URDF however needs to explicitly define the
**geometry type** of visual elements, which can be either primitive shapes or
meshes.

> **Important Note**: It is not a good idea to simply declare all visual (or
> collision) elements as meshes, as it is far more efficient to use primitive
> shapes where possible.

To set the URDF geometry type for visuals, you can use the `Define Geometry`
operator in Phobos' Object editing panel. Again you can first select all object
of the same geometry type and then apply the operator.

In most cases it is a good idea to select all meshes and apply the Blender
option: `Object->Apply->Rotation & Scale`. This will apply the scaling of
objects to their mesh information (vertices) and applies the current
orientation to the mesh as well. After this option all object have zero
orientation. If this is not desired one can also only apply the `Scale`.

## Creating a Kinematic Skeleton

This topic is covered on its own page: [Kinematic Skeleton](Kinematic-Skeleton).

## Adding Collision objects

However, we also want to have objects representing collision in our model. This
is done with Phobos' `Create Collision Object(s)` operator. We start by
selecting the *visual* of our robot's head, then execute the operator. Choosing
the option **box** as *Collision Type* and ending the operator will automatically
place a box with the same dimensions as the visual on the layer for collision
objects:

![testwalker_collision_head](img/tutorials/basicmodelling/testwalker_collision_head.png)

We can also select multiple objects and create automatically correctly oriented
collision objects for them, for instance we could choose to represent the
cylindric shapes of the body and legs with collision boxes:

![testwalker_more_collisions](img/tutorials/basicmodelling/testwalker_more_collisions.png)

**Cylinder** would surely be a more appropriate type here. Anyway, we can add
the collision objects as necessary for our purposes and directly visually check
if they are appropriately sized with respect to the visuals. Of course, the
operator only allows to automate the process for simple shapes. If you have
more complicated visuals, you should consider approximating them with a number
of collision objects that you can create yourself, rotate and scale at will and
parent (`BONE_RELATIVE`) to the link as you please. Just make sure to set
the `type` properly in the custom properties of your custom collision
objects (or use the aforementioned operator) and change the *phobostype* to
'collision':

![geometry_settings](img/tutorials/basicmodelling/geometry_settings.png)

## Defining Masses and Inertia

Mass and inertia of the kinematic model are stored in the **inertial** objects
of Phobos. Therefore, you need to create inertial objects first, before you can
change the masses.

### Inertial objects

In order to automatically create inertial objects for a number of visual or
collision objects, select the respective links and use the `Create Inertials`
operator. See [Mass and Inertia](Mass%20and%20Inertia) for more information on
how Phobos and URDF handle mass and inertia data in your model. However, this
way all selected objects will get the same mass defined by the operator. <br/>
Another practical solution is to assign every visual object a custom property
`mass`, then select all visual objects and use the `Create Inertials` operator
with the option to derive the masses from the visual objects. <br/>
A simple possibility to create the custom property is to select all visuals
and use the `Edit` operator found in the `Custom properties` group of the `Model
Editing` tab of the Phobos UI. Afterwards, one can adapt the value of the custom
poverties of the individual visual objects.

### Mass

In order to change the mass for a link, select the respective *inertial* object
them and use the `Edit Mass/Inertia` button in the **Masses & Inertia** panel.
You can then set the object's mass manually. The mass can also be changed in
the Object property information panel.

> **Warning**: Changing the mass or the inertia of an object manually might
> lead to inconsistent data. Rather use the respective operator to achieve the
> changes.

If the masses were derived from the visual objects, one can also change the
mass property of the visual objects and recreate the inertial objects with
the `Create Inertials` operator.

## Specifying Motors

In order to add a motor to an existing joint, use the `Add motor` operator from
the **Hardware** section. At first, you need to select the motor type from the
list of defined motors and specify some more settings (**1**). After this the
motor type specific settings can be changed in the respective window (**2**).

![adding motors](img/tutorials/basicmodelling/adding_motor.png)

You can add your own motor definitions by following the instructions on the
[Motors](Motors) page.

## Adding Sensors

There are now some different ways to continue. Some sensors need
you to select specific objects or to enter some information to work correctly.
See the [Sensor Types](Sensors) for all information about specific sensors and
how to add them properly.

The next step is to give our robot some way to feel and recognize the world.
Adding sensor objects to a robot model is essential and so it is also covered
in Phobos. If you want to add some sensors to your robot just use the `Add
Sensor` Operator from the Phobos toolbar. You will have a list to choose your
sensor from. The steps are comparable to adding a motor. You can also define
your own sensor types.

There are now some different ways to continue. Some sensors require the
selection of specific objects or some other information to work correctly. See
[Sensor Types](Sensors) for all information about specific sensors and how to
add them properly.

## Adding Lights

Lights may be added either to a link of the robot or directly to the scene (for
representing external light sources, e.g. the sun). In order to add a light to
a link, select the link and see the [Lights](Lights) page for more information
regarding lights in Phobos.

## Defining Groups and Kinematic Chains

See [Groups and Chains](Groups-and-Chains) page for details on groups and
kinematic chains in Phobos.

## Optimizing a Model

See the [Performance Optimization](Performance-Optimization) for information
on how to modify your model to save disc space.

## Validating a Model

Selecting a robot and using the *Check Robot Dictionary* button in the *Inspect
Robot* panel produces an output containing information regarding erroneous and
missing data in the model. More information about model validity can be found
at [Model Validation](Model Validation).

## Compiling Materials

See the [Materials](Materials) page to learn how materials in Phobos work.
