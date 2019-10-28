We do here a brief introduction to the most common terminology.

# Task model
### Behavior tree
BT is a formalism for hierarchical representation and execution of procedures. It is possible to have a good introduction to behavior trees in [Marzinotto et Al.](https://pdfs.semanticscholar.org/1f96/14580b78f97b21df819fc9961753900f43da.pdf) 

* Behavior tree: Hierarchical model of tasks
* Nodes: Compound skills
* Leafs: Skill primitives
* Iterative tick-based system
* Sequential execution (left-right by default) using processors

### Processors
Processors defines the policy that a *compound* skill uses to access its children. We define the following processors:
* Sequential (AND): Process children in sequence. Skips finished (succeeded/failed) skills. Returns on first occurrence of a running skill.
* Selector (OR): Process children in sequence. Skips failed skills. Returns on first occurrence of a running or successful skill.
* Serial (LOOP): Process children in sequence. Restarts finished (succeeded/failed) skills. Returns on first occurrence of a running skill.
* ParallelFf (Parallel First Fail): Process children in parallel. Stop all processes if a child fails.
* ParallelFs (Parallel First Stop): Process children in parallel. Stop all processes if a child finishes (succeeded/fail).


# Data model

### Ontology
The ontology defines the knowledge domain for a robotic system.
It is a database of categories and concepts which describe the elements of the domain of interest, their properties, and their relations between each other.
Ontologies are defined in Description Logic (DL), a specialization of first-order logic, which is designed to simplify the description of definitions and properties of categories.
The ontology can be easily modified and extended to the user's need, e.g. to define a new domain or new robot components.

### World model
A world model is a semantic representation of the work environment including relevant objects and the robot itself.
Theses world model elements (objects with parameters) are defined explicitly in an ontology.
The world model represents the scene by spatially linking available elements resulting in a hierarchical scene graph.

***

# Skill model

Skills, either primitives or compound skills, are parametric operation that can be executed to modify the world model (world state), bringing it from an initial state to a final state.
A primitive represents the actual implementation of a atomic operation in the system.
Compound skills can be used to model more complex behavior by combining primitives in a hierarchical behavior tree.

### Primitive skill
Primitive skills are atomic actions in SkiROS.
They implement the code that actively changes the world model (e.g. by physically interacting with the environment).
Typical examples include MoveArm, NavigateTo, GripperCtrl, Locate and many more.

### Compound skill
Compound skills are composition of 2 or more skills, that are coordinated with the policy defined by the processor.
An example could be a simple pick skill, defined as a sequence of MoveArm and Grasp.

### Skill description
The skill description defines the interface of a primitive or skill for SkiROS on a semantic level.
The description is used to define pre- and post-conditions and required/optional parameters.
Each skill using this description inherits these conditions and parameters.
The explicit skill description allows us to dynamically swap primitives or skills that change the world state in the same way without caring about the implementation details.

### Skill parameters
Skill parameters make skills dynamic similar to function parameters.
We differentiate between required and optional parameters.
Note that parameters are propagated to the consecutive skills and can be accessed by their name.
Changes made to parameters are always persistent during the execution of a task.

### Skill conditions
Conditions come in two flavors: On the one hand, there are precondition that are used to evaluate if a primitive/skill should/can be executed. If any precondition is not met, the primitive/skill returns a failure. The failure status can be used in conjunction with _Processors_ to model more complex behavior.
On the other hand, there are post conditions that specify the target state after primitive/skill execution.
Both pre- and post-conditions are used to plan tasks.

