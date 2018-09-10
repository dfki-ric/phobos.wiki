Phobos allows to define, set and export poses of robots. Poses are sets of joint positions resulting in a certain posture of the system. Every robot defined in URDF has a *rest pose*, which is the posture resulting from all joints resting at their origin.

**TODO is this still available?**
In order to define a pose, follow these steps:
 1. Modify a robot's joints into the desired positions.
<<<<<<< HEAD
 2. Select the joints whose positions you want to include in the pose.
 3. Click the *Store Current Pose* button in the *Model Editing* panel.
<img src="img/store_poses.png" alt="Store pose button in the Blender GUI." style="width: 250px;"/>
 4. Select your robot in the *Robot* drop-down menu.                  
<img src="img/pose_select_robot.png" alt="Select pose drop-down menu." style="width: 250px;"/>
=======
 2. Select the joints which shall be included in the pose.
 3. Click the *Store Current Pose* button in the *Model editing* panel.
<img src="img/store_poses.png" alt="Store pose button in the Blender GUI." style="width: 250px;"/> **TODO Check image**
 4. Select your robot in the *Robot* drop-down menu.
<img src="img/pose_select_robot.png" alt="Select pose drop-down menu." style="width: 250px;"/> **TODO Check image**
>>>>>>> phobosV1
 5. Specify a name for the pose in the *Pose Name* text field.
<img src="img/name_pose.png" alt="Name pose text field." style="width: 250px;"/> **TODO Check image**

To set a previously defined pose, do the following:
<<<<<<< HEAD
 1. Click the *Load Pose* button in the *Model Editing* panel.
<img src="img/load_pose.png" alt="Load pose button in the Blender GUI." style="width: 250px;"/>
=======
 1. Click the *Load Pose* button in the *Model editing* panel.
<img src="img/load_pose.png" alt="Load pose button in the Blender GUI." style="width: 250px;"/> **TODO Check image**
>>>>>>> phobosV1
 2. Select your robot in the *Robot* drop-down menu.
 3. Select the pose you want to set from the *Pose Name* drop-down menu.
