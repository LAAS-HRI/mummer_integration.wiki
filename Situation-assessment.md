In this project, the situation assessment is provided by [Perspectives](), a set of component that use a middle-ware named [Underworlds]() that give us the ability to maintain a decentralized data structure representing parallel worlds states. Each parallel world contain a geometric representation of the space (with a scene tree) and high level symbolic representation of the relations over time (with a timeline of predicates)

This ability is used to maintain during collaboration, a real-time estimation of the current world state from the perspectives of the humans.


In this project, we choose to minimize the number of worlds state, here is the topology : 

env --> base---> robot_beliefs
           |---> human-1_beliefs
           |---> human-2_beliefs
            ...

