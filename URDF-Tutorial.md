# Visualizing objects in Rviz

## UR5 
In the case of this assignment, the UR5 was used. The goal of this tutorial is to make use of the original files as much as possible. This is done by making universal_robot a dependency and by creating a own package in which the changed files are located. This way, the original package of the UR5 is used and the package of robot-with-character is as small as possible.

### Robot-with-character package
The package that is made contains the following folders:

![package](https://user-images.githubusercontent.com/49899007/60253376-58148180-98cc-11e9-9a52-890bb02302be.png)

### URDF folder
This folder contains a custom base, a custom camera, a custom camera mount, a gripper from a robotiq package and the UR5 urdf.

![urdf](https://user-images.githubusercontent.com/49899007/60253919-3bc51480-98cd-11e9-9423-b5ef39adac6c.png)

