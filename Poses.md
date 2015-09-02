Phobos allows to define, set and export poses of robots, i.e. sets of joint positions resulting in a certain posture of the system. Every robot defined in URDF has a *rest pose*, i.e. the posture resulting from all joints resting at their origin.

In order to define a pose, follow these steps:
 1. Modify a robot's joints into the desired positions.
 2. Select the joints whose positions you want to include in the pose.
 3. Click the *Store Current Pose* button in the *Model editing* panel.
<img src="img/store_poses.png" alt="Store pose button in the Blender GUI." style="width: 250px;"/>
 4. Select your robot in the *Robot* drop-down menu.
![Select pose drop-down menu](img/pose_select_robot.png =250x)
 5. Specify a name for the pose in the *Pose Name* text field.
![Name pose text field](img/name_pose.png =250x)

To set a previously defined pose, do the following:
 1. Click the *Load Pose* button in the *Model editing* panel.
![Load pose button in the Blender GUI.](img/load_pose.png =250x)
 2. Select your robot in the *Robot* drop-down menu.
 3. Select the pose you want to set from the *Pose Name* drop-down menu.