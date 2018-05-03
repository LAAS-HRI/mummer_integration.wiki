### Situation assessment and perspective taking

The situation assessment component is a set of ROS nodes that use a middle-ware named [Underworlds](https://github.com/underworlds-robot), which give us the ability to maintain and share a decentralized data structure representing parallel/alternatives spatial-temporal worlds state representations. Each world contain a geometric representation of the space (with a scene tree containing nodes) and high level symbolic representation composed by temporal predicates.

This ability is used to maintain during collaboration, a real-time estimation of the humans beliefs, by filtering from each perspectives the knowledge of the robot.

The world state is composed by two mains worlds : 
* `env` which contain the static objets of the environment
* `base` which contain the objects in `env` and the agents (robot and humans)

And additional worlds representing the beliefs of the agents

### Installation instructions

### Usage