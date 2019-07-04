# Code structure of this package
## General
At first, the plan was to build a state machine. When we started designing, we came to the conclusion that it would be best to split up the main states into separate state machines. Near the end of our project, we stopped debugging the complete system with state machines and supporting nodes, and use a single state machine and a vision node. The vision node provides the face/dice/cup detection for the state machine. Planning a path and moving along that path is done by the state machine commanding the move group, from the package MoveIt. Controlling the gripper is done by commanding the node Robotiq2FGripperRtuNode from the package robotiq_2f_gripper_control.

## How the code was built chronologically
Below, a diagram is shown that gives an insight in how the code was developed.
It started with a pick&place program in ROS. Then, Python state machines were researched and a system was designed from there. This system consisted of a control state machine, state machines controlled by the state machine, and functions sending movements to the move group.
Then, Vision was added in a separate node. At this point, it only contains face recognition. Later, dice detection, pip detection, and cup detection is implemented.
To decrease the amount of nodes, the functions were split into the state machines and a move queue. A gripper control was implemented into the state machines, and a position memory node was added.
Huge lag spikes were observed throughout the system at this point, caused by the move queue waiting for the move group to finish the move before moving on. This was fixed by separating the execution of the move from the move queue; creating the move executor.
To make the layout less obscure, states were added.
Ini files were added to save waypoints separate from the state machines.
A first demo was due soon. For this, a state machine was made which asks the user what is happening, and then executing movements depending on the input.
Since the end of the project got closer, the debugging of the big system created was stopped, and the lessons learnt from there were used to implement vision into the demo.
Some more improvements led to the final code structure.

![](https://drive.google.com/uc?export=view&id=18s5KykcnhvAosxuWEakoW3mlzok43Kjl)

## Final code structure
### Nodes running the final program
Below, a diagram with the nodes is shown. There are three nodes from the package close_encounters_ur5, a gripper node, and move group nodes, that are running the final system. The state machine is called demo.py. The ini file is called demo.ini, and the vision node is called vision_node.
The red arrows are communication to nodes with other packages. Yellow arrows is communication with hardware. The black arrow is file reading. The green arrow is topics published by the vision node, and the orange service is a service provided by the vision node.

![](https://drive.google.com/uc?export=view&id=1ga7p8uYp4KKiJhrvZrd2T1XEWIVnaj83)
### State machine diagram of the final program
The state machine in the file demo.py is set up like shown in the diagram below. It starts with checking for people. If there are no people, it will stay in idle. If people are within around 3 meters, it will try to invite them. If a person is withing around one meter, it is assumed that this person wants to play, and the game sequence starts.
The game sequence starts with a set up: there must be no more dice in the tray. The player then has to roll the dice, and the bot will go to the state wait for turn. When there are dice in the tray again, it will move on to check score. When the score is checked, setup is run again, and the bot will try to roll the dice. The robot is programmed to make a mistake while rolling the dice once in a while, and it will go back to set up and try rolling again. The done rolling, it will check the score again. The round goes to the person with the highest score. When enough rounds are won (either 1 game or best out of 3 depending on the settings), the robot will react on the outcome.

![](https://drive.google.com/uc?export=view&id=1lq3qgwBNmIZhM9w_Fit9D3c6bvQNvRIt)
### Ways to improve the final program
The program was planned to consist of more state machines, more support nodes, and more ini files. In the end, this was cut down into a single state machine with one support node and one ini file. 
One possible improvement is adding a move queue or move executor. This splits the sending to the move group from the state machine, which means the state machine can do other things while the queue/executor is busy with the move group. If wait=True in the go/execute command, no action can be done in the mean while. If wait=False, there is no direct feedback when the move is done, so only a CPU-heavy program can make sure it is there without too much delay. A custom node can take on a move, do the move with wait=True and give feedback when done. However, the mistake made with the original move queue and move executor is that they both connect to the move group, which results in some random movements with random speeds at from time to time. Therefor: DO NOT CONNECT TWO NODES TO THE MOVE GROUP! For inspiration, take a look at move_queue.py and/or move_executor.py.