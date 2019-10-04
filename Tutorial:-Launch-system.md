In this tutorial we describe the parameters necessary to launch the main SkiROS nodes. All launch files are contained in `skiros2/skiros2/launch` folder.


## Complete SkiROS system

[[/imgs/skiros2_architecture.png | height=300px | align="center" ]]

The complete SkiROS system is composed of skill manager, task manager, world model and GUI can be launched with `skiros.launch`. Parameters are:
* **workspace_dir**, defines the workspace folder. All the ontology files (.owl) in the folder will be loaded in the world model (see [[Tutorial: Edit ontology]] for more info). The workspace is also use as folder to load and save the run-time scene.
* **init_scene**, a scene to load at boot. The file must be in the directory specified in workspace_dir
* **verbose**, if true more debug message will be printed
* **reasoners_pkgs**, id of ROS packages containing reasoners for the world model. Note: loading _skiros2_std_reasoners_ is mandatory
* **debug**, if true launches the node in the python debugger
* **deploy**, if false, each node runs in a separate xterm
* **libraries_list**, names of packages containing skills or primitives
* **primitive_list**, names of primitive skills to load
* **skill_list**, names of compound skills to load
* **robot_ontology_prefix**, the name of the ontology defining the robot model (see [[Tutorial: Edit ontology]] for more info)
* **robot_name**, the robot model to load in the world model

## World model launch
The world model server can be launched with the following code:
```  
<node launch-prefix="$(arg prefix)" name="wm" pkg="skiros2_world_model" type="world_model_server_node" respawn="true">
    <param name="workspace_dir" value="$(find my_package)/owl" />
    <arg name="init_scene" value="my_scene.turtle"/>
    <arg name="verbose" value="false"/>
    <arg name="reasoners_pkgs" value="[skiros2_std_reasoners]"/>
    <arg name="debug" value="$(arg debug)"/>
</node>
```
The parameters are the following:
* **workspace_dir**, defines the workspace folder. All the ontology files (.owl) in the folder will be loaded in the world model (see [[Tutorial: Edit ontology]] for more info). The workspace is also use as folder to load and save the run-time scene.
* **init_scene**, a scene to load at boot. The file must be in the directory specified in workspace_dir
* **verbose**, if true more debug message will be printed
* **reasoners_pkgs**, id of ROS packages containing reasoners for the world model. 
* **debug**, if true launches the node in the python debugger
## Skill manager launch
To launch the skill manager, we suggest to use the launch file included in skiros2, with the following:
```
  <include file="$(find skiros2)/launch/skill_mgr.launch">
      <arg name="verbose" value="false"/>
      <arg name="debug" value="false"/>
      <arg name="libraries_list" value="[my_package_name]"/>
      <arg name="primitive_list" value="[my_primitive1, my_primitive2]"/>
      <arg name="skill_list" value="[my_skill1, my_skill2]" />
      <arg name="robot_ontology_prefix" value="my_ontology"/>
      <arg name="robot_name" value="my_robot"/>
  </include>
```
Where the parameters are:
* **verbose**, if true more debug message will be printed
* **debug**, if true launches the node in the python debugger
* **libraries_list**, names of packages defining skills or primitives
* **primitive_list**, names of primitive skills to load. 
* **skill_list**, names of compound skills to load
* **robot_ontology_prefix**, the name of the ontology defining the robot model (see [[Tutorial: Edit ontology]] for more info)
* **robot_name**, the robot model to load in the world model

## GUI launch
The GUI is implemented as a plugin for rqt. In a launch file you can use the following code:
```
<node name="skiros_gui" pkg="rqt_gui" type="rqt_gui" args="-s gui.skiros" output="screen" />
```

