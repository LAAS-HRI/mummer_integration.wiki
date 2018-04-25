The [semantic route planner](https://github.com/LAAS-HRI/semantic_route_description) uses the ontologenius package to find a route between two places.

the ontological files are in the `files` folder of the package. In this folder, you will find three files:
- place_description.owl: Contains the declaration of all classes and properties to describe a shopping center
- adream_mall.owl: contains the individuals of the shopping center (shops, corridors, doors, ...)
- route_cost.owl: contains the cost declaration

### Launch the semantic route description

Fisrt, launch the ontoloGenius with the semantic_route_description's files:
```
$ roslaunch semantic_route_description route_ontology.launch
```
A graphical user interface will be launched but you don't have to use it.

Now, you can run the semantic_route_description:
```
$ rosrun semantic_route_description description
```

### Call the route description

The services definition is the following:
```
string from
string to
string persona
bool signpost
---
Route[] routes
float32[] costs
string[] goals
```

The service will give you three arrays in return. All arrays are the same size and give you a route (string array), a cost for each corresponding route and the final location for each corresponding route.

### Persona usage

For the persona parameter, you have six types of persona that you can combine with the `_` delimiter:
 - lambda
    - knowing
    - notKnowing
 - disabled
    - disabled_knowing
    - disabled_ notKnowing
 - young
    - young_knowing
    - young_ notKnowing
 - old
    - old_knowing
    - old_ notKnowing

## Route region usage

---
A route region can start from a place, a path or a region and **must** end at a place.
Usually, we start from robot_infodesk (or robot_infodesk_2, ...).

---

To get the route from **robot_infodesk** to **burger_king** only with regions and interfaces, call the getRouteRegion service as follows:
```
$ rosservice call /semantic_route_description/get_route_region "{from_: 'robot_infodesk', to: 'burger_king', persona: 'lambda'}"
```

When you make this request, you should have the following result:
```
routes:
  -
    route: [adream_experiment_room, door_C, outside, ff_door_1, first_floor]
  -
    route: [adream_experiment_room, door_D, outside, ff_door_1, first_floor]
  -
    route: [adream_experiment_room, door_E, outside, ff_door_1, first_floor]
  -
    route: [adream_experiment_room, door_h20, adream_hall, elevator_1, first_floor]
  -
    route: [adream_experiment_room, door_h20, adream_hall, stairs_1, first_floor]

costs: [7.2, 7.2, 7.2, 4.16, 6.0]

goals: [burger_king, burger_king, burger_king, burger_king, burger_king]
```

***
**For more complex use, refer to the [readme](https://github.com/LAAS-HRI/semantic_route_description/blob/master/README.md) package file.**
***