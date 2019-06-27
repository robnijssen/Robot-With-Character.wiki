# Vision node

In order to perceive the world around itself and react to its surroundings the robot needed vision sensing in the form of a webcam (Logitech C270). The camera also acts as a focal point, an ‘eye’, for the robot. This is because eye contact is a very characteristic trait of a living creature. We use the capabilities of OpenCV3.3.1 and ROS inside a python script. The Vision module is comprised of three distinct parts, the face detection, dice/pip detection, and cup detection.
Explaining how the OpenCV parts inside the script work, is not inside the scope of this tutorial. For more information regarding this subject, please take a look at this link:
 https://pythonprogramming.net/loading-images-python-opencv-tutorial/ 

We made a ROS python script which makes use of a rosservice to make sure we only run the vision class we need at that specific moment. This way we don't need to start the camera each time we need to check a different part. 

To add your own vision modules, make sure you create it as a class for that specific module. Then add your own mode inside the service file ( catkin_make after doing this)  and add your module inside the vision node in this function in the same way we did it: 

` def set_vision_checks(self, mode): ` 

        if mode.mode == 0:

            faceRecognition.mode = False

            diceMain.mode = False

            cupRecognition.mode = False

        elif mode.mode == 1:

            faceRecognition.mode = True

            diceMain.mode = False

            cupRecognition.mode = False

        elif mode.mode == 2:

            faceRecognition.mode = False

            diceMain.mode = True

            cupRecognition.mode = False

        elif mode.mode == 3:

            faceRecognition.mode = False

            diceMain.mode = False

            cupRecognition.mode = True

        else:

            rospy.logwarn("Vision: Tried to set unknown mode.")

        return visionConstants.result
`


for more information about rosservice, please refer to this link: 

http://wiki.ros.org/ROS/Tutorials/WritingServiceClient%28python%29 

When a specific mode is activated, it will start publishing the data needed for the statemachine. For example, it will publish whether or not there is a cup detected.




