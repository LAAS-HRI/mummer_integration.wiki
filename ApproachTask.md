# Usage prerequisites
Install `move_base_msgs` ROS package.

`sudo apt-get install ros-$(rosversion -d)-move-base-msgs`

# Usage

When the navigation is launched, an **action server** named `/m_approach` is available. Its type is a [move_base_msgs/MoveBase](http://wiki.ros.org/move_base_msgs) action type. To use an action server please refer to this [page](http://wiki.ros.org/actionlib).

## Goal 
The goal type of a move_base action is [geometry_msgs/PoseStamped](http://docs.ros.org/api/geometry_msgs/html/msg/PoseStamped.html).

For the approach, the frame_id of the goal **must be** the frame of the human footprint to approach and have a name matching this regex: `(mocap_)?human-[0-9]+_footprint` (e.g. _mocap_human-42_footprint_ and _human-1337_footprint_ would match but _human-12_ or _human_footprint_ would not. Furthermore, the frame_id must be available on [tf](http://wiki.ros.org/tf).

The position of approach is then given in the human footprint frame which has its x axis positive in front of the human, y to his/her left and z ascending normal to the ground. Thus, if the approached human moves, the approach point stays at the same distance and orientation from him/her The z value is discarded and always set to 0. **If the approach point has a distance to the human less than 0.1 meter, the approach point is set to x = 0.5m, y=0.0m** (at 50cm in front of the human).

## Result
Nothing. The action server returns succeeded if the goal has been reached by the robot.

## Feedback
The feedback type of a move_base action is [geometry_msgs/PoseStamped](http://docs.ros.org/api/geometry_msgs/html/msg/PoseStamped.html).

The feedback corresponds to the current position of the robot in the frame _map_ (according to what can be read in the feedback.header.frame_id variable).
