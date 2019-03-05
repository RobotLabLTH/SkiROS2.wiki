
This tutorial explains how to create a primitive/skill from scratch using the default ROS workspace.
In the first part, we are creating a new skill package in the workspace and setting up the required files.
In the second part, we develop a simple primitive/skill.
The last part is concerned with integrating the developed primitive/skill into the system or testing it stand-alone.

# Part 1: Setting up the workspace

First, we have to navigate to the base directory for your skill.
This can be any folder in your catkin workspace, in our case, we we use the skill folder in the ROS workspace.

```sh
roscd
cd ../src/skills
```

Here, we create a new catkin package (`skills_sandbox`) that will contain all our newly developed skills.
The package requires the following dependencies:
   * build dependencies: `rospy`, `skiros2_msg`
   * runtime dependencies: `rospy`, `skiros2_msgs`, `skiros2_common`, `skiros2_resource`, `skiros2_skill`

You can create the catkin package by running:
```sh
catkin_create_pkg skills_sandbox rospy skiros2_msgs
```

After creating the package, you need to add the runtime dependencies in the `package.xml` file.
Stripped down, the file should look similar to this:
```xml
?xml version="1.0"?>
<package format="2">
  <name>skills_sandbox</name>
  <version>0.0.0</version>
  <description>The skills_sandbox package</description>
  <maintainer email="noname@todo.todo">noname</maintainer>
  <license>TODO</license>

  <buildtool_depend>catkin</buildtool_depend>
  <build_depend>rospy</build_depend>
  <build_depend>skiros2_msgs</build_depend>
  <build_export_depend>rospy</build_export_depend>
  <build_export_depend>skiros2_msgs</build_export_depend>
  <exec_depend>rospy</exec_depend>
  <exec_depend>skiros2_common</exec_depend>
  <exec_depend>skiros2_msgs</exec_depend>
  <exec_depend>skiros2_resource</exec_depend>
  <exec_depend>skiros2_skill</exec_depend>
</package>
```

Furthermore, we have to enable the python setup in the `CMakefile` by uncommenting `catkin_python_setup()`.
Stripped down, the file should look similar to this:
```cmake
cmake_minimum_required(VERSION 2.8.3)
project(skills_sandbox)

find_package(catkin REQUIRED COMPONENTS rospy skiros2_msgs)
catkin_python_setup()
catkin_package()
include_directories(${catkin_INCLUDE_DIRS})
```

Additionally, you need to create a python setup file that registers your python packages.
In your main folder, create a file named `setup.py` that should have the following format:
```python
from distutils.core import setup
from catkin_pkg.python_setup import generate_distutils_setup

# fetch values from package.xml
setup_args = generate_distutils_setup(
    packages=['<your_package_1>', '<your_package_2>', '<...>'],
    package_dir={'': 'src'},
)
setup(**setup_args)
```

Note that you have to add each python package in your src folder here.


Finally, your can create a new python package for your skill(s), e.g. test_skill.
For the sake of understanding, we create three separate files here containing the skill descriptions, the skill primitives and the compound skills.
Note that you can also simply using a single file.

```sh
mkdir test_skill
cd test_skill
touch __init__.py

touch descriptions.py
touch primitives.py
touch skills.py
```

Do not forget to add `test_skill` to the packages in the setup file.



# Part 2: Implementing primitives


Implementation of `descriptions.py`:
```python
from skiros2_skill.core.skill import SkillDescription
from skiros2_common.core.params import ParamTypes

class TestPrimitive(SkillDescription):
    def createDescription(self):
        #=======Params=========
        self.addParam("Force", 0.0, ParamTypes.Required)

class TestSkill(SkillDescription):
    def createDescription(self):
        pass
```


Implementation of `primitives.py`:
```python
from skiros2_common.core.primitive import PrimitiveBase
from descriptions import TestPrimitive

class test_primitive(PrimitiveBase):
    def createDescription(self):
        self.setDescription(TestPrimitive(), self.__class__.__name__)

    def onPreempt(self):
        return self.success("Stopped")

    def onInit(self):
        return True

    def onStart(self):
        self.index = 0
        f = self.params["Force"].value
        print "Send force {}".format(f)
        return True

    def execute(self):
        self.index += 1
        if self.index > 10:
            return self.success("Done")
        return self.step("")
```

# Part 3: Implementing skills

Implementation of `skills.py`:
```python
from skiros2_skill.core.skill import SkillBase, Selector, State
from descriptions import TestSkill

class test_skill(SkillBase):
    def createDescription(self):
        self.setDescription(TestSkill(), self.__class__.__name__)

    def expand(self, skill):
        skill.addChild(self.getSkill(":TestPrimitive", ""))
        #skill.last().specifyParamDefault("Force", 0.0)
        skill.addChild(self.getSkill(":TestPrimitive", ""))
        skill.last().specifyParamDefault("Force", 1.0)
```

Or, an equivalent implementation with shorter syntax:

```python
from skiros2_skill.core.skill import SkillBase, Selector, Serial, State
from descriptions import TestSkill

class test_skill(SkillBase):
    def createDescription(self):
        self.setDescription(TestSkill(), self.__class__.__name__)

    def expand(self, skill):
        skill.setProcessor(Serial()) #Sequential, Selector, ParallelFf, ParallelFs
        skill(
              self.skill(":TestPrimitive", ""),
              self.skill(":TestPrimitive", "", specify={"Force": 1.0})
        )
```

# Part 4: Skill integration

Have a look how to configure and launch SkiROS with your skills [[here | Tutorial: launch system]].

