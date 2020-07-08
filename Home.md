# What is SkiROS?
<img src="https://raw.githubusercontent.com/wiki/RVMI/skiros2/imgs/skiros2_architecture.png" alt="The skiros architecture"	title="skiros architecture" width="450" align="center"/>
  
The *Skill-based platform for [ROS](http://wiki.ros.org/) V2 (SkiROS2)*  is a platform to create complex robot behaviors by composing _skills_ - modular software blocks - into [behavior trees](https://en.wikipedia.org/wiki/Behavior_tree_(artificial_intelligence,_robotics_and_control)).

Robots coordinated with SkiROS can be used in partially structured environments, where the robot has a good initial understanding of the environment, but it is also expected to find discrepancies, fail using initial plans and react accordingly.

## Features

SkiROS integrates in one solution several features to support the development of intelligent robotic systems. 

* __World model__ - A semantic RDF database for users to store information about the environment, run queries and integrate algorithms to reason on the data at a semantic level.  

* __Robot behavior designer__ - Don't write static code, but rather design a behavior for your robots that is adaptable to different situations. SkiROS is based on the Behavior Tree (BTs) model and it provides a python DSL to model BTs with few lines of code. In contrast to majority of other BT frameworks, SkiROS doesn't come with an integrated graphical IDE, but it still provides a _GUI_ to monitor the execution.

* __Skill system__ - The skill system helps keeping your behaviors organized, modular and reusable. Behavior trees in SkiROS are clustered into groups of one or more nodes, namely _skills_, which become the fundamental building blocks to program robot behaviors. Skills are parameterizable, and embed pre- and post-conditions to ensure their execution is valid and necessary at any point in time. You can organize skills into packages and deploy different solutions importing the necessary skills from the necessary packages as plugins. At deployment time the _skill manager_ node loads the desired skills and provides an interface to execute and monitor them. The skills can be parametrized and executed through the SkiROS _GUI_, or directly through a ROS service for integrated solutions.  

* __ROS action support [(standard lib add-on)](https://github.com/RVMI/skiros2_std_lib)__ - Integrate easily ROS actions as _primitive_ skills and coordinate their execution with Behavior Trees.  

* __Task planning [(standard lib add-on)](https://github.com/RVMI/skiros2_std_lib)__ - Task splanning can be used to expand some branches of the behavior tree dynamically. Formal _task planning_ methods guarantee to find the optimal skill sequence after an in-depth analysis of the state space. The SkiROS base skill set includes a task planning skill based on the fast downward PDDL planner. The planning domain and problem for the planner are generated automatically from the world model state and the resulting plan is automatically converted into an executable behavior tree.  
