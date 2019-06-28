# State Machine in ROS with Python

## Intro
In the package close_encounters_ur5, there is a python script callen state_machine.py. It contains a blueprint to make state machines with in ROS with Python. Every state is an object of a class, preventing long lists of if/elif/else statements and such. 

## How to build a state machine for a single ROS node
To build a working state machine using this method, a few classes must be defined and instantiated. One class must be made with the StateMachineBlueprint, and a few classes must be made with the StateBlueprint. Then, all of the classes must all be instantiated, and the runAll function must be started. The example below shows the steps above.

`#!/usr/bin/env python`
`import sys`
`import rospy`

`"""import the blueprints"""`
`from state_machine import StateMachineBlueprint as StateMachine`
`from state_machine import StateBlueprint as State`

`"""define a class using the StateMachineBlueprint"""`

`class ExampleMachine(StateMachine):`
	`def __init__(self):`
		`# init state is Idle`
		`StateMachine.__init__(self, Idle())`

`"""define some states"""`

`class FirstState(State):`
	`def transitionRun(self):`
		`rospy.loginfo("FIRST STATE")`
	`def mainRun(self):`
		`rospy.sleep(0.1)`
	`def next(self):`
		`if not some_input:`
			`return ExampleMachine.firstState`
		`else:`
			`return ExampleMachine.secondState`

`class SecondState(State):`
	`def transitionRun(self):`
		`rospy.loginfo("SECOND STATE")`
	`def mainRun(self):`
		`rospy.sleep(0.1)`
	`def next(self):`
		`if some_input:`
			`return ExampleMachine.secondState`
		`else:`
			`return ExampleMachine.firstState`



`if __name__ == '__main__':`
	`try:`
		`# start a new node`
		`rospy.init_node('statemachine_take_turn_node', anonymous=True)`
		`rospy.loginfo("Take turn: Node starting.")`

		`"""things like instantiating other classes and/or initiating services/topics can be done here"""`

		`some_input = False # this can be updated with a subscriber, a function or any other external influence`

		`"""the classes for the state machine are instantiated here"""`
		`#<statemachine_name>.<state_without_capital_first_letter> = <state_class_name>()`
		`ExampleMachine.firstState = FirstState()`
		`ExampleMachine.secondState = secondState()`
		`ExampleMachine().runAll() # the program will stay in this function till shutdown`

	`except rospy.ROSInterruptException:`
		`pass`

## How to build a state machine for multiple ROS nodes
Build a state machine for multiple nodes using this method works the same as for a single node, though some way of communicating must be established between the nodes. 

## Things to add to the program
For use in the Robot With Character project, a few things are added to be as efficient as possible. Constants, variables, callback functions, and other functions are all put into a separate instantiated class. Some functionalities are put into other nodes without a state machine to be accessed by all nodes.

## How the blueprints work