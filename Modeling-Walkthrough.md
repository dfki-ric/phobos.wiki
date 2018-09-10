<<<<<<< HEAD:Modeling-Walkthrough.md
   
> **Note**: The following page and linked pages are currently (June 2018) not up-to-date with
>     the latest ``master`` or ``release`` branch. We apologize for this inconvenience, but we
>     had to postpone updating the documentation until we have reached a point where are sure it
>     is going to stay valid for longer than two weeks.

## Overview

In this walkthrough we will take a look at how to build a complete robot model with Phobos, all the way from creating the kinematic and visual layout, over adding collision bodies and motors to finalize the model by adding sensors and optimizing memory consumption. We will of course need a working [installation](Installation) of Blender and Phobos. Also, if you are completely new to Blender, make sure to have a look at the [Blender Basics](Blender%20Basics) so you don't get lost along the way.

=======
## Overview

In this walkthrough we will take a look at how to build a complete robot model with Phobos, all the way from creating the kinematic and visual layout, over adding collision bodies and motors to finalize the model by adding sensors and optimizing memory consumption. We will of course need a working **TODOL**[installation](Installation) of Blender and Phobos. Also, if you are completely new to Blender, make sure to have a look at the **TODOL**[Blender Basics](Blender%20Basics) so you don't get lost along the way.

>>>>>>> phobosV1:Modeling Walkthrough.md
Once you get the idea of how everything works with Blender and Phobos, you will find that there are numerous approaches to putting together a robot. It depends on what you start working from. If your intent is to model a non-existent robot for use in simulation only, starting out with creating the visuals of it may be reasonable, whereas if you're working with blueprints starting with the kinematic skeleton may be the better way. Even more so, there is no necessity for a visual robot representation, so if you only need a URDF for e.g. motion planning and intend to work with simplified collision bodies only, you may choose to entirely skip this step.

For the purpose of this walkthrough, we will however start with the visual objects, as these usually are the most precise representation of an actual robotic system and thus get all the dimensions right, especially in the case of CAD data import.

<<<<<<< HEAD:Modeling-Walkthrough.md
Modelling a robot in Phobos is performed through following steps. Clicking on any step will bring you to a more detailed description of that step.
=======
We will walk you through the following steps of model editing:
**TODOL**
>>>>>>> phobosV1:Modeling Walkthrough.md

- [Creating a Visual Robot Representation](#creating-a-visual-robot-representation)
- [Creating a Kinematic Skeleton](#creating-a-kinematic-skeleton)
- [Adding Collision Objects](#collision-objects)
- [Defining Masses and Inertia](Mass%20and%20Inertia)
- [Specifying Motors](motors)
- [Adding Sensors](#sensor-objects)
- [Compiling Materials](Visuals%20and%20Materials)
- [Adding Lights](Lights)
- [Defining Groups and Kinematic Chains](Groups%20and%20Chains)
- [Optimizing a Model](Model%20Optimization)
- [Validating a Model](Model%20Validation)

## Creating a Visual Robot Representation

### Building a Robot from Scratch

We will not cover working with Blender to create and arrange objects or even editing meshes here, as there are plenty of tutorials and videos out there. Essentially, what you want to build is a hierarchy of objects, parented to one another in such a way that pairs of objects can be connected with joints to represent the robot's kinematics later on. For this purpose, it is easiest to build the robot in its *rest pose*, i.e. the way it will look like when all its joints are at their origin position.

### Importing a Robot from CAD

One of the nice features of virtually all CAD software is that you can export a part consisting of a number of smaller parts into an equal number of 3D files, for instance STL. We can make use of this and import these files to put together our robot. See **TODOL**[Importing from CAD](Importing%20from%20CAD).

### Finalizing visuals

For the purposes of this tutorial, we're going to use the example robot distributed with Phobos:

**TODO update image**
![testwalker_import](img/tutorials/basicmodelling/testwalker_start.png)

Once we have our visuals, we have to let Phobos know that they are *visual* objects by assigning the proper *phobostype*. Select all visual objects and run *Set phobostype*  from the Phobos toolbar, choosing *visual* as the type to be assigned.

> **Important Note**: In most cases, it is a good idea to "finish" an operator by running another operation; hitting **A** (and thus executing the selection operator) will do the trick. The issue is that operators are continuously re-executed when you change a parameter or switch the object selected as active in Blender (in which case the previous changes of the executing operator will be un-done first).

Next, we have to specify the geometry types of the visual elements. Unfortunately, Blender does not remember the "shape" of objects after their creation - for Blender, a cube and a sphere are both merely mesh data residing in a container called 'object'. URDF however needs to explicitly define the *geometry type* of visual elements, which can be either primitive shapes or meshes.

> **Important Note**: It is not a good idea to simply declare all visual (or collision) elements as meshes, as it is far more efficient to use primitive shapes where possible.

To set the URDF geometry type for visuals, you can use the `Set Geometry Type` operator in Phobos' Object editing panel.


## Creating a Kinematic Skeleton

This topic is covered on its own page: [Kinematic Skeleton](Kinematic%20Skeleton).

## Adding Collision objects

However, we also want to have objects representing collision in our model. This is done with Phobos' `Create Collision Object(s)` operator. We start by selecting the *visual* of our robot's head, then execute the operator. Choosing the option 'box' for 'coll_type' and ending the operator will automatically place a box with the same dimensions as the visual on the layer for collision objects:

**TODO update image**
![testwalker_collision_head](img/tutorials/basicmodelling/testwalker_collision_head.png)

We can also select multiple objects and create automatically correctly oriented collision objects for them, for instance we could choose to represent the cylindric shapes of the body and legs with collision boxes for some reason

**TODO update image**
![testwalker_more_collisions](img/tutorials/basicmodelling/testwalker_more_collisions.png)

though 'cylinder' would surely be a more appropriate type here. Anyway, we can add the collision objects as necessary for our purposes and directly visually check if they are appropriately sized with respect to the visuals. Of course, the operator only allows to automate the process for simple shapes. If you have more complicated visuals, you should consider approximating them with a number of collision objects that you can create yourself, rotate and scale at will and parent (`BONE_RELATIVE`!) to the link as you please. Just make sure to enter the `geometry/type` properly in the custom properties of your custom collision objects (or use the aforementioned operator) and change the *phobostype* to 'collision'.
<<<<<<< HEAD:Modeling-Walkthrough.md

## Defining Masses and Inertia

### Mass

In order to set the mass of one ore more visual or collision objects, select them and use the *Set Mass* button in the *Masses & Inertia* panel. You can then either define the object's mass manually or use its existing *rigid body mass* property, if exisiting. Else, this option will produce a warning and set the object's mass to 0.001.

## Inertial objects
+In order to automatically create inertial objects for a number of visual or collision objects, you need to have set their mass previously. If this is given, all you need to do is select the links the objects are attached to and hit the *Create Inertial Object(s)* button.
+See [Mass and Inertia](Mass%20and%20Inertia) for more information on how Phobos and URDF handle mass and inertia data in your model.

## Specifying Motors
=======
>>>>>>> phobosV1:Modeling Walkthrough.md

In order to specify a motor, select one or more links and use the *Attach Motor* button in the *Object Editing* panel. You can the specify the type and properties of the motor or the motors. For more information on motors, see the [Motors](Motors) page.

## Adding Sensors

<<<<<<< HEAD:Modeling-Walkthrough.md
The next step is to give our robot some way to feel and recognize the world. Adding sensor objects to a robot model is essential and so it is also covered in phobos.
If you want to add some sensors to your robot just use the *Add/Edit Sensor* button from the phobos toolbar. You will have a list to choose your
sensor from. There are now some different ways to continue. Some sensors need you to select specific objects or to enter some information to work correctly.
See the [Sensor Types](Sensors) for all information about specific sensors and how to add them properly.
=======
The next step is to give our robot some way to feel and recognize the world. Adding sensor objects to a robot model is essential and so it is also covered in Phobos. If you want to add some sensors to your robot just use the `Add/Edit Sensor` Operator from the Phobos toolbar. You will have a list to choose your sensor from. There are now some different ways to continue. Some sensors require the selection of specific objects or some other information to work correctly. See **TODOL**[Sensor Types](Sensors) for all information about specific sensors and how to add them properly.
>>>>>>> phobosV1:Modeling Walkthrough.md

## Adding Lights

Lights may be added either to a link of the robot or directly to the scene (for representing external light sources, e.g. the sun). In order to add a light to a link, select the link and see the [Lights](Lights) page for more information regarding lights in Phobos.

## Defining Groups and Kinematic Chains
See [Groups and Chains](Groups%20and%20Chains) page for details on groups and kinematic chains in Phobos.

## Optimizing a Model
See the [Performance Optimization](Performance%20Optimization) for information on how to modify your model to save disc space.

## Validating a Model

Selecting a robot and using the *Check Robot Dictionary* button in the *Inspect Robot* panel produces an output containing information regarding erroneous and missing data in the model. More information about model validity can be found at [Model Validation](Model Validation).

 ## Compiling Materials

<<<<<<< HEAD:Modeling-Walkthrough.md
+See the [Visuals and Materials](Visuals%20and%20Materials) page to learn about materials in Phobos.
=======
See [mass and inertia](Mass%20and%20Inertia) to learn how Phobos and URDF handle mass and inertia data in your model. After that, all you have to do is select your links and hit the `Create inertial object(s)` button.
>>>>>>> phobosV1:Modeling Walkthrough.md
