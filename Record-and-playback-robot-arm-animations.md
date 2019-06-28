### Intro

If you want to create more of your own movements, the easiest way is to create a new sequence of pose goals and play it back. After testing the multiple options MOVEIT has(joints states, pose goals and Cartesian paths), we found out you get the most smooth motions if you plan and execute a Cartesian path. This smooth movement will result in a more realistic 'character'. However, some functional movements (movements that don't really add character but are needed to play the dice game) still need to be planned with either joint or pose goals so we kept this functionality. 

We created a program that eases the process of creating a new sequence of movements. What this program does is essentially save the current joints states and end effector pose (x, y, z, rx, ry, rz, w). By free jogging the real arm and pressing ENTER in the terminal, you can quickly create a new file that contains your recorded sequence. 

We save the poses to a .ini file. A useful feature of this file type is that you can add a section name for different parts. 

If you want more information about this file type and how to use it in python, please take a look at this link. 

https://docs.python.org/3/library/configparser.html 

### How to record a new animation

To create a new .ini file containing an animation with either joint values or pose values, launch: 

`roslaunch close_encounters_ur5 arm_drivers.launch` 

After that, run:

` rosrun close_encounters_ur5 joint_angles_to_ini.py `

The program will guide you through the process. Make sure the actual robot state shows up in rviz. If that is not the case, try to reconnect to the robot and make sure you follow the set-up in the README.

### How to play back a recorded animation 

Launch the movement program with:

` rosrun close_encounters_ur5 movement_tester.py `

This is a node made for testing purpose only. After testing the move, you can use the values or complete .ini file in your state machine. 


 The movement_test_node will ask you to provide the path to the .ini file you want to playback. Make sure you provide the right path, otherwise the program will not work. 

In our case:

` /home/ubuntu/catkin_ws/src/Robot-With-Character/close_encounters_ur5/inifiles ` 

The program will ask if you want to use either joint states, pose goals or a Cartesian path. It will also ask how many key points you want to play back and which section name you want to use. Make sure to fill in the correct amount of key points you want to test. You can find the amount of key points by opening the .ini file you just created. just count the amount or look at the bottom of the file. 

If you want to use a Cartesian path or pose goal, fill in Pose_Goals for the section name. For joint states, use the section name: Joint_States. 

It is a good idea to check all the movements you make before implementing them in a state machine for example. This is because sometimes MOVEIT will solve the movements differently than how you recorded it and you will not end up with the movement you wanted. 