## Package content
This package was made for adding a base to the UR5 arm and to put a gripper on the end-effector of the UR5. Some extra objects, like a camera, are added to the visualization as well.
For the visuals of the UR5, the original files of universal_robot are used. Every file that had to be changed, is in this UR5 package. 

For the visuals and the controller of the gripper, they are added to this package. The same for the visuals of the camera.

The base_link of the UR5 is in the exact same place as world. This is because of the method of recording movements in the close_encounters_ur5 package.

## Gazebo
The complete robot arm is implemented in Gazebo. This means that the seperate parts have inertia and that the controllers are working correctly. The controllers for the arm and for the gripper can be used seperately, with rostopic pub or with making a python script.

The issue with the current implementation in Gazebo is the ground_plane. The base_link of the robot arm is in the exact same spot as world. The top plate of the base that is currently used is slightly below the base_link. This means that the top plate of the base is underneath the ground_plane. In Gazebo, bodies are not able to move through the ground_plane. This creates problems.

## Adding or changing bodies
For more detailed information, look at https://github.com/robnijssen/Robot-With-Character/wiki/URDF-Tutorial
### Adding static bodies
For adding static bodies, a STL file can be used. These files can be made in programs like SolidWorks or Inventor. The size of the STL file are thousand times as big as the ones used for simulation, so a scale is used. For Gazebo, inertia must be added. 

One example of a static body added to the urdf can be found in base.urdf. This is linked to the part under the header <--base--> in ur5_robot.urdf.xacro

### Adding moving bodies
For adding moving bodies, different STL files are used. These files are linked to each other and the link can be used as a joint. The details for this can be found here: http://wiki.ros.org/urdf/XML/joint

The UR5 arm is made this way. So is the robotiq gripper, which is in the robotiq_description in this package.

After following the previous steps, controllers are necessary for controlling the joints. One example for a controller is gripper_controller_ur5.yaml, which is in the controller folder of this package. This is further explained in https://github.com/robnijssen/Robot-With-Character/wiki/URDF-Tutorial

More information about controllers can be found here: http://gazebosim.org/tutorials/?tut=ros_control 