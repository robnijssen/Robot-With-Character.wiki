
***
# State Machine in ROS with Python

## Intro
In the package close_encounters_ur5, there is a python script callen state_machine.py. It contains a blueprint to make state machines with in ROS with Python. Every state is an object of a class, preventing long lists of if/elif/else statements and such. 

## How to build a state machine for a single ROS node
To build a working state machine using this method, a few classes must be defined and instantiated. One class must be made with the StateMachineBlueprint, and a few classes must be made with the StateBlueprint. Then, all of the classes must all be instantiated, and the runAll function must be started. The example below shows the steps above.

```python
#!/usr/bin/env python
import sys
import rospy

"""import the blueprints"""
from state_machine import StateMachineBlueprint as StateMachine
from state_machine import StateBlueprint as State

"""define a class using the StateMachineBlueprint"""
class ExampleMachine(StateMachine):
	def __init__(self):
		# init state is Idle
		StateMachine.__init__(self, Idle())

"""define some states"""

class FirstState(State):
	def transitionRun(self):
		rospy.loginfo("FIRST STATE")
	def mainRun(self):
		rospy.sleep(0.1)
	def next(self):
		if not some_input:
			return ExampleMachine.firstState
		else:
			return ExampleMachine.secondState

class SecondState(State):
	def transitionRun(self):
		rospy.loginfo("SECOND STATE")
	def mainRun(self):
		rospy.sleep(0.1)
	def next(self):
		if some_input:
			return ExampleMachine.secondState
		else:
			return ExampleMachine.firstState



if __name__ == '__main__':
	try:
		# start a new node
		rospy.init_node('statemachine_take_turn_node', anonymous=True)
		rospy.loginfo("Take turn: Node starting.")

		"""things like instantiating other classes and/or initiating services/topics can be done here"""

		some_input = False # this can be updated with a subscriber, a function or any other external influence

		"""the classes for the state machine are instantiated here"""
		#<statemachine_name>.<state_without_capital_first_letter> = <state_class_name>()
		ExampleMachine.firstState = FirstState()
		ExampleMachine.secondState = secondState()
		ExampleMachine().runAll() # the program will stay in this function till shutdown

	except rospy.ROSInterruptException:
		pass
```


## How to build a state machine for multiple ROS nodes
Building a state machine for multiple nodes using this method works the same as for a single node, though some way of communicating must be established between the nodes. 

In the case of the close_encounters_ur5 state machines, one state machine controls multiple other state machines. Each of these state machines is linked to a state in the control state machine. Control is the higher level and gives the general state, while the other state machines are lower level controlling sub states. 

The control node publishes on a topic that the lower level nodes are subscribed to. These nodes stay in an idle state, till commanded to start running. When one of them is activated, it will do its thing and at some point publish feedback on its own topic. The control node is subscribed to all of the feedback topics, and it will change states depending on the feedback, and thus changing which node is active at a certain time.

## Things to add to the program
For use in the Robot With Character project, a few things are added to be as efficient as possible. Constants, variables, callback functions, and other functions are all put into separate instantiated classes. Also, some functionalities are put into other nodes without a state machine to be accessed by all nodes. 

One example of a supporting (non-statemachine) node is the vision node, which prepares everything for the vision, and then waits. When its mode is set to something other than 0 via a service, it starts checking something, and the results are published on topics. The state machines can set the mode to make the vision node check if there are dice in frame of the camera. The state machines can then check that topic to, for example, determine which state to go to.

## How the blueprints work
### StateMachineBlueprint
The StateMachineBlueprint has two functions; __init__ and runAll. __init__ sets the initial state for use in runAll. In runAll, a while loop is run which keeps running till rospy says to shutdown (for example when CTRL+C is pressed). The iteration of the while loop starts with checking if the state must be changed using the next function of the state it is in. It then checks if there was a change in state. If the state changed, the transitionRun of the new state will be run, and the current state will be overwritten with the next state. Then, the mainRun of the current state is run.

### StateBlueprint
As mentioned in the StateMachineBlueprint, the StateBlueprint basically tells the program that every state should at least have the three defined functions; transitionRun, mainRun, and next. transitionRun is run when a state is started, mainRun will be looped while in that state, and next is run to check for state changes between each iteration of mainRun. The function next must therefor return the object of the next state. An example from the example: `return ExampleMachine.firstState`
