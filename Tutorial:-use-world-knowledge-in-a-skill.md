Before following this tutorial, make sure your went through the data model overview, skill overview and skill tutorial.

The world model is a core tool in the skill developer's toolbox to store and organize the necessary knowledge.

As introduced in the data model overview, the world model is a graph where nodes are Elements and edges are relations between them.

# Element parameter

An Element can be included as skill parameter. Lets take as example the _follow_pose_ tutorial in _skiros2_lib_test_:

```python
class PoseMover(SkillDescription):
    def createDescription(self):
        #=======Params=========
        self.addParam("Pose", Element("skiros:TransformationPose"), ParamTypes.Required)
        self.addParam("Direction", 0, ParamTypes.Required, description="x: 0, y: 1, z: 2")

```

Here a parameter `Pose` is defined as an Element of type _skiros:TransformationPose_. The type is important as it defines which Elements are accepted in input. The most general type is _sumo:Object_, that allows to parameterize the parameter with any element in the world model. Using more specific types constraints more the selection. The hierarchy of types is described in the SkiROS ontology, for more details on which types are available and how to add new ones have a look at the ontology tutorial. 

# Access element properties

Each element contains a set of properties (e.g. position, color, etc). To access an element property:

```python
from skiros2_common.core.world_element import Element

pose_element = Element("skiros:TransformationPose")
pose_element.setProperty("X", 10.0)
x = pose_element.getProperty("X").value
```


# Handling spatial properties

Sometimes it is necessary to handle several properties related to a specific topic. This requires to define some methods for e.g. conversion or to reason on the data. We collect these methods into discrete reasoners. At the moment the only reasoner included in SkiROS is the spatial reasoner, handling spatial properties. This is defined in the _skiros2_std_lib_ package. The most relevant properties handled by the spatial reasoner are: Position, Orientation, FrameId, BaseFrameId and LinkedToFrameId. The spatial reasoner helps to store e.g. transformations into Elements. The use of reasoner's convertions can be accessed using the `setData` and `getData` functions. For example: 

```python
    def execute(self):
        obj = self.params["Object"].value
        ref = self.params["ReferencePose"].value
        obj.setData(":PoseStampedMsg", ref.getData(":PoseStampedMsg"))
```
In this example, a skill is retrieving two Elements from its parameters and then is setting the Pose of the Object equal to the Pose of the ReferencePose. This implies retrieving and setting several properties at once. To get the whole list of datatypes handled by the spatial reasoner are:

* TransformMsg, geometry_msgs/Transform
* PoseMsg, geometry_msgs/Pose
* PoseStampedMsg, geometry_msgs/PoseStamped
* Position
* Orientation
* OrientationEuler
* Size

Another example:

```python
class linear_mover(PrimitiveBase):
    def createDescription(self):
        self.setDescription(PoseMover(), self.__class__.__name__)

    def execute(self):
        pose = self.params["Pose"].value
        direction = self.params["Direction"].value
        position = pose.getData(":Position")
        position[direction] = position[direction] + 0.1
        pose.setData(":Position", position)
        self.params["Pose"].value = pose
        if self._progress_code<10:
            return self.step("Changing position to: {}".format(position))
        else:
            return self.success("Done")

```

