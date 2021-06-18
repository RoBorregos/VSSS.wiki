# Integration
## Overview

Since the project is developed by a team of several people, the main objetive was splited into small tasks to make easy the team work and to make sure that everyone can be working on his own without the compromise of other person's work. Integration takes as its main scope to make sure that the other areas can communicate and that there are no issues when working in different environments *(e.g. C++, Python)*. To achieve this the use or Robot Operating System **(ROS)** was necessary.

ROS is an open source collection of frameworks and libraries that facilitates the development of a project, dividing it into small packages that are independent of each other. The integrated libraries of Ros include [interfaces](https://docs.ros.org/en/foxy/Concepts/About-ROS-Interfaces.html) to send custom interfaces between the areas.

## Actual state

The current version that we are using is [**ROS2 - Foxy**](https://docs.ros.org/en/foxy/Releases/Release-Foxy-Fitzroy.html) in a [Linux 20.04](https://docs.ros.org/en/foxy/Installation.html) environment.

These are the areas of software that we had:

- [Vision](https://github.com/RoBorregos/VSSS/wiki/Vision)
- [Strategy](https://github.com/RoBorregos/VSSS/wiki/Strategy)
- [Path-planning](https://github.com/RoBorregos/VSSS/wiki/Path-Planning)
- [Control](https://github.com/RoBorregos/VSSS/wiki/Control)

And the process starts with the first one (from top to down), each one do its own corresponding algorithm and needs to send the output generated to the next one, which need to to the same process.

<hr>

The architecture of the system should look something like this:

<img src='./Images/VSSS_ROS_Arqui.png' width='800'>

Also we defined a state machine that represent how the nodes would need to communicate and process information:

<img src='./Images/VSSS_State_machine.jpg' width='800'>

Getting this high level analysis of the requirements planned, it was easier to figure out what is needed in a ROS2 [Workspace](https://docs.ros.org/en/foxy/Tutorials/Workspace/Creating-A-Workspace.html#background).

<hr>

In ROS2 the architecture to follow was to:
1. Create a [Package](https://docs.ros.org/en/foxy/Tutorials/Creating-Your-First-ROS2-Package.html#what-is-a-ros-2-package) for each area that needs its own environment.
2. Create a ROS2 [Node](https://docs.ros.org/en/foxy/Tutorials/Understanding-ROS2-Nodes.html#nodes-in-ros-2) inside each package that represents the real area.
3. Define the [Topics](https://docs.ros.org/en/foxy/Tutorials/Topics/Understanding-ROS2-Topics.html) that are going to be between the nodes.

Developing the above procedural the graph flow representation made by a ros2 library [rqt graph](https://docs.ros.org/en/foxy/Tutorials/Topics/Understanding-ROS2-Topics.html#rqt-graph) is the following:

<img src='./Images/VSSS_ros2_rqt_graph.jpg' width='800px'>

## Additional modifications and improvements

Since the development of the publishers and subscribers is ready there is still pending the integration of each script that is going to do the algorithm work. 

Some TODOS tasks are:

* Define if the final endpoint is going to be from control to other node or just from control to communicate to the robots.

* Integrate the script of each area.

* Test all the Nodes working correctly and measuring performance.

## References

Useful links to learn more about ROS2 for this project:

* [Create a publisher in C++](https://docs.ros.org/en/foxy/Tutorials/Writing-A-Simple-Cpp-Publisher-And-Subscriber.html#write-the-publisher-node)

* [Create a subscriber in C++](https://docs.ros.org/en/foxy/Tutorials/Writing-A-Simple-Cpp-Publisher-And-Subscriber.html#write-the-subscriber-node)

* [Create a publisher in Python](https://docs.ros.org/en/foxy/Tutorials/Writing-A-Simple-Py-Publisher-And-Subscriber.html#write-the-publisher-node)

* [Create a subscriber in Python](https://docs.ros.org/en/foxy/Tutorials/Writing-A-Simple-Py-Publisher-And-Subscriber.html#write-the-subscriber-node)