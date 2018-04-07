The situation assessment component represent the symbolic relations among objects and agents with stamped predicates that compose the timeline for each parallel world state. 

Here is some examples : "isMovingFrom(robot,map)" or "isSpeakingTo(robot,human-42)"

The situation assessment component generate a set of predicates, however externals component can add new predicates to the Underworlds database by using the ROS services [StartPredicate]() and [EndPredicate](). The predicates generated with ROS will then be broadcast through the topics `current_predicates` and `all_predicates` (like any other predicates generated).

### The predicates list

* isPerceiving(X,Y)
* isVisibleFrom(X,Y)
* isMovingFrom(X,Y)
* isClose(X,Y)
* isNear(X,Y)
* isAbove(X,Y)
* isIn(X,Y)
* isOnTop(X,Y)
* isSpeakingTo(X,Y)
* isLookingAt(X,Y)
