# AI architectures 

## The simplest base of AI is known as Rule AI
_Generally implemented has IF statements or event based triggers._

### Finite state machines 

_The idea is that an AI is doing one action in loop and when an event is triggered, the AI will change is state and do something else as long as the state requirement is met._

### Game tree Search 

_The world is in a particular state, and the agent has a number of choices that it can make, and the player actions change the world state and the agent will react to the new World state_

### Multi Agent Approaches (E.G Flocking)

_This Ai tries to mimic the natural behavior of normal animals flocking. The idea is the agents will keep in the same area of other agents and behave the same way as the other agents._

### Machine Learning 
_In a simulated neural network, the AI trough trial and error will try to learn to accomplish a certain task and rewire it'self in order to to simulate learning and experience_ 

## This AI can be divided in 2 

1. **Hand-Authored** _such as Rule Based, FSM, Behavioral trees..._
2. **Computational Intelligence** _Search, multi-Agent, machine Learning_

**_Predictability and authorial control versus adaptability and novelty_**



## Finite State Machines 

_It consists of:_

1. A set of states
2. Transition of states
3. Input or events that change this states 

It's best to draw this finite state machine in order to outline the connections for the states 

## Behavioral trees 

The idea of this trees is allow complex behavior to be built with a simple components.

The BT is a tree of nodes 
At each update the root node is updated

_When a node is updated, also the children of the nodes will be updated_
A ticked node returns this statuses: 
1. **Success**
2. **Running**
3. **Failure**

The running state is there to represent operations that might need _multiple frames_ to be completed.

### Node types 

**Leaf Nodes** they have no children and represent the actions the node can make.
They do actions that can't be broken down to simpler actions
It's status translate to _**"Action is done"**_, _**"The action cannot be done"**_ or _**"The action is still in processes"**_

**Decorator nodes** May have one child and they are able to modify it's children behavior.
it can work as an **Inverted**: if the child returns a success then return a failure.

A **Repeater** it runs the child a number of times, or forever. 
Most frameworks allow you to create your own decorator node

**Composite Nodes** can have multiple children and tick the execution of the Children nodes.
They run each child in order, and if one child returns a failure, it will stop and return a failure. It will return a success if all the children will return a success.

There is a different kind of Composite node known as a **Selector node**.
It will run each child in order, and if a child returns a failure, it will move to the next child, then if any of the Children nodes return success, The selector will stop and return Success. 

## The BlackBoard

it is often useful to share data between nodes, and it can be done trough a blackboard(or a data context) 

A Blackboard defines variables, which can be read and written by the nodes.
A blackboard can be local to an agent, share between few agents or global to all agents. 
It might be a good idea to not give all AI the same Blackboard, it would cause telepathy and non fun game scenarios.  

watch this: https://www.gdcvault.com/play/1023382/AI-Behavior-Editing-and-Debugging


