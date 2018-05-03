The pointing planner finds a place where the robot will be able to show one or several objects (landmarks) to the human.


## Installation

We provide a docker to build and use the software, see https://github.com/LAAS-HRI/move4d_ros_docker

You can also install on your environment. For now you can follow the steps described in the [Dockerfile](https://github.com/LAAS-HRI/move4d_ros_docker/blob/master/Dockerfile_build).

## Usage

If you use the move4d_ros_docker project and successfully built the docker images, you can call `make run`, which is identical to:
```
docker run --net=host -e ROS_MASTER_URI=${ROS_MASTER_URI} move4d_ros
```
which will start a container linked to your host network (`--net=host`), with the same `ROS_MASTER_URI` env variable,
and launch the `pointing_planner pointing_planner_dbg.launch` file. See the [pointing_planner package](https://github.com/LAAS-HRI/pointing_planner)

## Interface

### Planning
You can request a planning either by a [service](https://raw.githubusercontent.com/LAAS-HRI/mummer_integration_msgs/master/srv/PointingPlanner.srv) or an [action server](https://github.com/LAAS-HRI/mummer_integration_msgs/raw/master/action/Pointing.action). They provide the same interface:

~/plan (service mummer_integration_msgs/PointingPlanner)
~/PointingPlanner (action mummer_integration_msgs/Pointing)
**input**
* `target_landmark` (string) name of the landmark of the place the human wants to reach
* `direction_landmark` (string) name of the landmark the robot will use to provide route directions
* `human` (string) id of the human

the three inputs must be a frame name in tf

**output**
* `robot_pose` (geometry_msgs/PoseStamped) position for the robot to point at the direction_landmark
* `human_pose` (geometry_msgs/PoseStamped) position for the human to see the direction_landmark and the robot, and eventually the target_landmark
* `pointed_landmarks` (string[]) list of visible landmarks names (it is [] (empty), [<direction_landmark>] or [<direction_landmark>,<target_landmark>])

### Parameters

See the [pointing_planner/params/Parameters.yaml](https://github.com/LAAS-HRI/pointing_planner/blob/master/params/Parameters.yaml) for details about the available parameters, and the pointing_planner and [move4d_ros_lib](https://github.com/laas/move4d_ros_lib) documentation

### Other

**visibility service**
~/visibility_score ([pointing_planner/VisibilityScore](https://github.com/LAAS-HRI/pointing_planner/blob/master/srv/VisibilityScore.srv)): gets the visibility score from a point in space (the `agent_name` can actually be any 
tf frame name). That is the visibility score at 360 degrees around that point: 0. means good visibility and 1. means not visible. The boolean `is_visible` returns (`score<vis_threshold`).

