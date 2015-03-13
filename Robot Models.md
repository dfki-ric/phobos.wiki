## Structure of robot models

To understand how Phobos represents robots in Blender, it's informative to take a look at URDF first, the format to which the kinematic data of our Phobos models will ultimately be exported. URDF is a very well-documented format and wherever the information provided here may be missing something or not make intuitive sense, you can have a look at URDF's [documentation](http://wiki.ros.org/urdf/XML/model) to get a better idea of how it works.

In fact, we highly recommend that you take a look at [URDF](http://wiki.ros.org/urdf/XML/model).

Seriously, go [check it out](http://wiki.ros.org/urdf/XML/model) now! We mean it!

---

### Robot Kinematics

#### Links, joints, armatures and bones

URDF models consist of *links* defining coordinate frames relative to which objects for visualisation and collision detection can be arranged. These links themselves are placed relative to one another as defined in the accompanying *joints*, one joint connecting two links at a time. Thus a tree is built from these links interconnected by joints, forming a hierarchical, branching kinematic chain (thus the name *link*). Fortunately, Blender also arranges 3D objects in a hierarchy, enabling essentially a WYSIWYG (What-you-see-is-what-you-get) approach when emulating URDF. However, there are some limitations, the most important one being that *links* and *joints* are not represented as separate objects. This is due to the simple fact that Blender objects always contain a transformation relative to their parent object and thus the transformation information of a joint can be incorporated in an object that already represents a *link*.

Such "superlinks" containing their parent joint's information are represented in Blender using *armature* objects. Each such armature contains a single *bone* which in turn saves the constraints defined for the related joint. By establishing parent-child relationships between links and thus placing the child link relative to the parent link in its parent's local coordinate frame, we can implicitly specify the corresponding joint transformation. Every link in turn contains its own child objects, which are regular blender mesh objects representing the robot's shape both visually (*visual* objects) and for purposes of collision simulation (*collision* objects).

![Simple bone with two visuals](img/bone_2heads.png)

*An armature with one bone representing a link and two attached visual objects (we used Blender's mascot Suzanne here). The dashed lines indicate parent-child relationships.*

![Simple bone with two visuals](img/bone_2heads_collisions.png)

*The same link as above, this time with the attached collision objects.*

![Simple bone with two visuals](img/bone_2heads_mixed.png)

*Overlaying both object types illustrates how Blender simplifies approximating the actual robot with a reasonably detailed collision model.*

#### Joint constraints

In URDF, there are a number of different joint types, listed as follows (taken from the URDF website on [joints](http://wiki.ros.org/urdf/XML/joint)):

- revolute - a hinge joint that rotates along the axis and has a limited range specified by the upper and lower limits.
- continuous - a continuous hinge joint that rotates around the axis and has no upper and lower limits
- prismatic - a sliding joint that slides along the axis, and has a limited range specified by the upper and lower limits.
- fixed - This is not really a joint because it cannot move. All degrees of freedom are locked. This type of joint does not require - the axis, calibration, dynamics, limits or safety_controller.
- floating - This joint allows motion for all 6 degrees of freedom.
- planar - This joint allows motion in a plane perpendicular to the axis.

All these different types of joints can be represented in blender using the constraint definitions available for bones of Blender's armatures. Remember that every link is defined using one armature. Each of these armatures contains exactly one bone, which is oriented along the axis that defines the joint. Along or around this axis (depending on the type of joint), constraints can be set to limit the movement of the joint both in Blender (so that it is not possible to set a joint position in Blender that the real robot is not capable of) and are later imported by MARS. To save you the tedious work of setting all different constraints by hand, Phobos provides the **Define Joint Constraint(s)** button for this that simply let's you choose the type of joint and type in the desired limits. As all constraints are defined in the local coordinate frames of the individual bones, it is entirely possible to set all constraints of identical joints (if, for instance, a robot possesses multiple identically-built legs) at once. Furthermore, the dynamic properties maximum effort and maximum velocity can also be set using the same operator.

#### Inertial Data

There are more types of objects you can place in Phobos, though. Most notably for the kinematic description of a robot, it is possible to place *inertial objects* as children of links. While *inertial "objects"* do not exist in URDF, using such objects in Blender allows to easily and visually redefine the center of mass of links and attaching information on the associated inertia tensors. It even makes it possible to calculate the link inertia information automatically, as described in the [mass and inertia](Mass and Inertia) section.

#### A note on armatures and bones

Blender's armatures are designed for building a skeleton of an animated character, consisting of multiple *bones* which can be linked to one another and constrained in their movement. Due to a number of technical details, we chose not to use one armature per model and one bone per "superlink" - as may be intuitive -, but instead one armature object per link, with each armature containing one single bone. This among other things simplifies copying and pasting of entire limbs with their attached visual and collision objects. However it also complicates certain tasks, such as encoding and switching between robot poses. Using multiple armatures was the most effective solution for the feature set wet implemented initially, but we may well change this design in the future.

### Representation of non-kinematic Data

Beyond the information contained in URDF that can be directly represented in Blender, there are other data fields which have no direct parallel in Blender models. Luckily, Blender allows to assign custom properties to every object in a scene, enabling to store any piece of information in an object that URDF specifies.   Moreover, this also enables the definition of further variables for use in SMURF, a format annotating URDF to extend it with information on e.g. motors and sensors.

![Decomposition of the different elements from which Phobos models are composed in Blender.](img/phobos_elements.png)

*Decomposition of the different elements from which Phobos models are composed in Blender. These elements can be arranged in Blender on different layers, thus avoiding confusion or obstruction of view when editing very complex models.*
