# Usage prerequisites
Follow the [[installation instructions|Navigation]]

# Usage

When the navigation is launched, an **action server** named `/m_move_to` is available. Its type is a [move_base_msgs/MoveBase](http://wiki.ros.org/move_base_msgs) action type. To use an action server please refer to this [page](http://wiki.ros.org/actionlib).

## Goal 
The goal type of a move_base action is [geometry_msgs/PoseStamped](http://docs.ros.org/api/geometry_msgs/html/msg/PoseStamped.html).

The point given as a goal is the point the robot will try to reach.

## Result
Nothing. The action server returns succeeded if the goal has been reached by the robot.

## Feedback
The feedback type of a move_base action is [geometry_msgs/PoseStamped](http://docs.ros.org/api/geometry_msgs/html/msg/PoseStamped.html).

The feedback corresponds to the current position of the robot in the frame _map_ (according to what can be read in the feedback.header.frame_id variable).
