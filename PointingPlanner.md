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

**~/plan** (service mummer_integration_msgs/PointingPlanner)  
**~/PointingPlanner** (action mummer_integration_msgs/Pointing)  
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
tf frame name). That is the visibility score at 360 degrees around that point: 0. means good visibility and 1. means not visible. The boolean `is_visible` returns (`score<=vis_threshold`).

## Visibility Grid
The visibility of objects is not computed on line, but read from a grid. The grid is loaded from a file in [laas_models](https://github.com/LAAS-HRI/laas_models), in [move4d/data](https://github.com/LAAS-HRI/laas_models/blob/master/move4d/data/visibility_grid_bin). Recomputing the grid requires move4d_gui.

## Troubleshooting

### Errors
Errors message that can occur during the service/action call

| Error message | reason | fix |
| :------------ | :----- | :-- |
| "nDimGrid Error : out of bands in dimension" | an agent is out of the boundary of the environment | move the agents |
| | | change the p3d_set_env_box line in the p3d file (eventually update the visibility grid to cover the new env box |
| | | check the localisation of the agents, their names, tf,... |
| "no valid pointing solution found. Try to relax the constraint parameters" | the planner couldn't find a solution respecting the constraints | Try to relax the constraint parameters: env_box, parameters of the pointing_planner |
| | | You can't always get what you want 
| | | Check the environment description matches the real one (p3d file, visibility grid) |
| | | Other inconsistencies can cause this error: human perception error,... | 
| no joint correspondances set for robot PEPPER_ROBOT | no problem | |
| move4d.visibilitygrid.pointingplanner.data no human set |  | if the error is before calling the planner, no problem
| | | otherwise, check the `/pointing_planner/human_mgmt` parameters |
| ... | | |