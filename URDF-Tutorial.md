# Visualizing objects in Rviz

## Visualization of the whole package
The complete environment with base, play field, camera and robot arm can be seen in the picture below:

![ScreenshotURDF](https://user-images.githubusercontent.com/49899007/60519575-1cbaee00-9ce4-11e9-9dae-a34bf0e17cc8.png)


## UR5 
In the case of this assignment, the UR5 was used. The goal of this tutorial is to make use of the original files as much as possible. This is done by making universal_robot a dependency and by creating a own package in which the changed files are located. This way, the original package of the UR5 is used and the package of robot-with-character is as small as possible.

## Robot-with-character package - Folder explanation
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


## Robot-with-character package - File explanation
In this part of the tutorial, individual files are explained. For example, on how to add static objects, how to add a controller to a moving object and how to arrange the different launch files to work correctly.

### Static objects
For this example, the custom base is explained. 

![base](https://user-images.githubusercontent.com/49899007/60265863-0f1df680-98e7-11e9-8f29-d429321a7ee3.png)

At the top of the base.urdf file, you can see the macro name and params. You can refer to the name and these params later on.

Next the joint where the two objects are linked, in this case the custom base and the base_link of the UR5 robot, is created. In this case the joint is fixed, so it is not able to move. Other kind of joints are explained later on. 

After creating the joint, the values of the link (the custom base) are filled in. When using Gazebo, it is really important to make sure the object has mass and inertia.

The meshes are used in line 33 and 47. The STL is loaded in. The mesh of line 33 is solely for visuals. The mesh of line 47 is solely for collision purposes. A scale of 0.001 is used, due to the fact that the simulation uses much smaller objects then are drawn in programs like SolidWorks or Inventor.

You can add colors and materials in a urdf file as well, but in this case the base is plain grey.

### Moving objects
Disclaimer: Only already existing urdf/xacro files from other developers are used for moving objects, like the arm and the gripper. 

For this example, the already existing robotiq gripper urdf.xacro is used. This is in the next folder: ~/ur5/robotiq_description/urdf

![robotiq](https://user-images.githubusercontent.com/49899007/60267213-024ed200-98ea-11e9-8954-ec10b340a3b0.png)

Several links are linked together with joints. As you can see in the picture, the joint is from the type "revolute". This means it can rotate around. More information about the different joint types can be found here: http://wiki.ros.org/urdf/XML/joint

In the case of the robotiq gripper, mimic is used for the different joints. This means that all the joints are able to be moved with controlling just one joint. More information about 'mimic' can be found here: http://wiki.ros.org/urdf/XML/joint

Other from the multiple links that are linked together with joints that are of a type that can rotate around, not much is different. The individual links still need mass and inertia for Gazebo and the links are still connected in relation to their 'parent link'.

To make sure the "revolute" joint type is able to rotate, a controller is mandatory. This is explained in the next chapter.

### Controller
For this example, the custom controller for the robotiq gripper is explained. The controller is in this folder: ~/ur5/controller.

![Gripper_controller](https://user-images.githubusercontent.com/49899007/60268276-578be300-98ec-11e9-84a7-b4c7c4ab0450.png)

As stated in the picture above, this controller only controls robotiq_85_left_knuckle_joint. This is due to the mimic function explained in moving objects part. This controller can be used individually with publishing to /gripper_controller/follow_joint_trajectory/goal via rostopic pub or via a python script.

### Combining different urdf files
Combining the different urdf files is done in ur5_robot.urdf.xacro and in ur5_joint_limited_robot.urdf.xacro (when using limited:=true). For the explanation, ur5_robot.urdf.xacro is used.

![combining_urdf](https://user-images.githubusercontent.com/49899007/60269037-fbc25980-98ed-11e9-8d42-c9a540fedef6.png)

At line 10, the UR5 visualization is added. At line 19, the gripper is added. This gripper is directly linked to the parent 'ee_link'. It is only rotated 180 degrees around the roll axis.

At line 25 a ground plane is added to the Gazebo simulation. This information is not used in this project.

At line 31, the custom base is added. This object is linked to 'world'. The position of this object can be seen in line 34.

At line 37 the camera mount is added. The parent link is 'ee_link'. The position of the camera mount in relation to the parent link can be seen in line 40.

At line 44, the camera is added. The parent link is 'ee_link'. The position of the camera in relation to the parent link can be seen in line 47.

## Launch file
To launch the simulation, a launch file is needed. In comparison to the original files, some things are altered. The example that is used for this tutorial is the demo.launch in the folder: ~/src/ur5/launch

![demo_launch](https://user-images.githubusercontent.com/49899007/60272007-a1c49280-98f3-11e9-84fd-4924cc486e80.png)

As can be seen in line 14, the file that is linked towards is in the same launch folder as the demo.launch. This means that the file that this launch file is referring to, is altered as well. 

In line 45, you can see that the file is in ur5_moveit_config. This is in the original universal_robot package and is not altered.

For launch files, it is kind of like a web. One launch file links to an other that links to an other again. All the files that are in ~/src/ur5/launch are altered to fit the purpose of this project, namely being able launch it in Rviz and in Gazebo with controllers and surrounding objects. 

## Making your own package

In case you want to make your own package with an UR5 in some sort of similar fashion, I suggest you to copy the exact same files as showed at the start of this tutorial and alter them in such a way that they can communicate with each other.


