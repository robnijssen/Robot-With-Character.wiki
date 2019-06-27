# Visualizing objects in Rviz

## UR5 
In the case of this assignment, the UR5 was used. The goal of this tutorial is to make use of the original files as much as possible. This is done by making universal_robot a dependency and by creating a own package in which the changed files are located. This way, the original package of the UR5 is used and the package of robot-with-character is as small as possible.

### Robot-with-character package - Folder explanation
The package that is made contains the following folders:

![package](https://user-images.githubusercontent.com/49899007/60253376-58148180-98cc-11e9-9a52-890bb02302be.png)

### URDF folder
This folder contains a custom base, a custom camera, a custom camera mount, a gripper from a robotiq package and the UR5 urdf.

![urdf](https://user-images.githubusercontent.com/49899007/60253919-3bc51480-98cd-11e9-9423-b5ef39adac6c.png)
All of the files in the URDF folder are changed in comparison to the original ones. The 'main' files are the ur5_robot.urdf.xacro and the ur5_joint_limited_robot.urdf.xacro. In here, all of the other urdf/xacro files are combined to publish the complete robot arm to robot_description.

### Meshes folder
This folder contains several STL files. All of them are added on top of the UR5 ones that are in the universal_robot package. These files are all linked to their own urdf files. 2001.stl is the camera mount, basev_1.STL is our custom base, logitech_webcam_c270.STL is the webcam that is used for the project. The schunk files are not used. The used gripper is in the robotiq_description folder.

![meshes](https://user-images.githubusercontent.com/49899007/60256413-c27bf080-98d1-11e9-96c3-4b9a5b9ffe1b.png)

### Config folder
This folder contains one file. This is ur5.srdf. This file is to disable certain collisions, so it is a very important file in order to simulate. 

![config](https://user-images.githubusercontent.com/49899007/60257495-daed0a80-98d3-11e9-985f-1a31ace7cc8f.png)

### Controller folder
This folder contains one file. This is the custom controller for the gripper. The controller is used to simulate the movements of the gripper joints in Rviz and Gazebo.

![controller](https://user-images.githubusercontent.com/49899007/60263146-4046f880-98e0-11e9-8c42-d19cc0ce65ce.png)

### Launch folder
This launch folder contains several launch files, which are all connected to each other in one way or an other. The ur5_upload.launch is used in the ur5.launch file. For Rviz, demo.launch is used. For Gazebo, ur5.launch is used.

![launch](https://user-images.githubusercontent.com/49899007/60264408-6752f980-98e3-11e9-980f-8e44b3f793af.png)

### Other folders
The robotiq_description and robotiq_gazebo folders are directly from an other github:

`git clone https://github.com/utecrobotics/robotiq`

The scripts folder was for testing purposes. It has no real use other then testing if the robot arm and the controllers work correctly.
