The situation assessment component represent the symbolic relations among objects and agents with stamped predicates that compose the timeline for each parallel world state. 

Here is some examples : "isMovingFrom(robot,map)" or "isSpeakingTo(robot,human-42)"

The situation assessment component generate a set of predicates, however externals component can add new predicates to the Underworlds database by using the ROS services [StartPredicate]() and [EndPredicate](). The predicates generated with ROS will then be broadcast through the topics `current_predicates` and `all_predicates` (like any other predicates generated).

### The predicates list

* **isPerceiving(X,Y)** when X perceive Y (given by perception, when the robot perceive a human, a predicate is generated)
* **isVisibleFrom(X,Y)** when X is visible from Y, X can be an object or an agent and Y an agent
* **isMovingFrom(X,Y)** when X is moving relatively to Y, X and Y can be objects or agents
* **isClose(X,Y)** when X and Y distance < 1.0m
* **isNear(X,Y)** when X and Y distance < 2.0m
* **isAbove(X,Y)** when X bounding-box is above Y bounding-box
* **isIn(X,Y)** when X bounding-box is above Y bounding-box
* **isOnTop(X,Y)** when X bounding-box is on top of Y bounding-box
* **isSpeakingTo(X,Y)** when X speak to Y (X and Y are agents)
* **isLookingAt(X,Y)** when X is looking at Y (X and Y are agents at the moment)

### How to subscribe to the situation assessment

todo
