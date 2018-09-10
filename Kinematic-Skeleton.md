<<<<<<< HEAD:Kinematic-Skeleton.md
Links and joints are handled as Blender *armatures* and *bones* in Phobos, as explained [here](Structure%20of%20Robot%20Models#links-joints-armatures-and-bones). It is possible to position the 3D cursor at a specific location (**LMB** or 3D Cursor values displayed in the transform panel to the right of the 3D view), create a Blender *armature* and set the *phobostype* to 'link'. It's however easier to use Phobos' `Create Link(s)` operator for that.
=======
Links and joints are handled as Blender *armatures* and *bones* in Phobos, as explained **TODOL**[here](Structure%20of%20Robot%20Models#Links, joints, armatures and bones). It is possible to position the 3D cursor at a specific location (**LMB** or 3D Cursor values displayed in the transform panel to the right of the 3D view), create a Blender *armature* and set the *phobostype* to 'link'. It's however easier to use Phobos' `Create Link(s)` operator for that.
>>>>>>> phobosV1:Kinematic Skeleton.md

![addlinks_3dcursor](img/tutorials/basicmodelling/addlinks_3dcursor.png)

The operator can either place a link at the 3D cursor or place multiple links at the origins of selected visual objects (choose `selected objects` for 'location' in the operator menu). This will place links in the position and with the orientation of the selected visuals:

![addlinks_selected_objects](img/tutorials/basicmodelling/addlinks_selected_objects.png)

<<<<<<< HEAD:Kinematic-Skeleton.md
The problem here is that not all links are placed sensibly. As they not only represent the reference frames for links, but also the positions of joints between the links (see [here](Structure%20of%20Robot%20Models#links-joints-armatures-and-bones)), it is not always helpful to directly parent the objects to the newly created links using the `parent object(s)`.
=======
The problem here is that not all links are placed sensibly. As they not only represent the reference frames for links, but also the positions of joints between the links (see **TODOL**[here](Structure%20of%20Robot%20Models#links-joints-armatures-and-bones)), it is not always helpful to directly parent the objects to the newly created links using the `parent object(s)`.
>>>>>>> phobosV1:Kinematic Skeleton.md

If we have arranged our visual objects in a tree already, we could additionally choose `parenting` to also parent the newly created bones to one another.

![addlinks_selected_objects](img/tutorials/basicmodelling/testwalker_object_tree.png)

The same problem as above applies: If the visual objects are not arranged properly, this will result in wrongly placed joints, as can be seen in the example picture, where the leg joints reside in the middle of the limb segments.

![addlinks_all_options](img/tutorials/basicmodelling/testwalker_create_links_full_options.png)

Thus this parenting method is best used only in case the origins of visuals are located in "link space".

It is possible to configure the name segments and prefix to be used for naming the newly created links. Finish the operator by hitting **A**. As you will notice, all our newly-created bones are already set to *phobostype* 'link'.

## Constraints

Joints are defined implicitly via the orientation of the links: most joints rotate around (or slide along) the long axis of the associated bone. If you select a bone, switch to *Pose Mode* and hit **R** twice to enter local rotating mode around Y, you can turn your joint around its axis:

![testwalker_turn_head](img/tutorials/basicmodelling/testwalker_turn_head.png)

Note that the long axis of pose bones is always their local Y axis. Using the `Define Joint Constraints` operator, it is possible to specify the constraints defined in URDF, which are then assigned to the joint. These constraint settings can also be edited manually in the displayed tab.

![testwalker_joint_constraints](img/tutorials/basicmodelling/testwalker_joint_constraints.png)

This will restrict the way the *pose bone* can be rotated in Blender to the same degree as on the actual robot.

## Finalize Kinematic Skeleton

Finally, after all armatures are placed correct and all *edit bones* are correctly oriented to match the joint axes, we have completed the kinematic model of the robot.

<<<<<<< HEAD:Kinematic-Skeleton.md
Back to [Modeling Walkthrough](Modeling%20Walkthrough#kinematic-skeleton). 
=======
Back to [Modeling Walkthrough](Modeling%20Walkthrough#kinematic-skeleton). **TODOL**
>>>>>>> phobosV1:Kinematic Skeleton.md
