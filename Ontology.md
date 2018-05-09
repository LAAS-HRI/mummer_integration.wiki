In this project, a semantic knowledge base has been implemented using ontologies.

## Why an ontology

This semantic basis can be used to describe the relationships between stores, between products, ... It can also be used to store all the stores in the mall and explain the type of store, the products they sell or other.

In this configuration, it is also used to make the link between the human name and the standardized name and vice versa.

Ontology has the advantage of allowing us to put in place rules of conceptualization and thus to check if all the knowledge does not have problems in order to guarantee the integrity of the data.

Finally, thanks to axioms, many properties and relationships can be deduced automatically thus simplifying the description of large sets.

## Software

To load ontological files, verify them, reason on the data and interrogate them, we used the software [ontologenius](https://sarthou.github.io/ontologenius/) developed at LAAS.
This software have been made to be used with ROS.

You will find all the ROS services that you can use on [this page](https://github.com/sarthou/ontologenius/wiki/Exploration) of his wiki.

## Useful information

[GUI usage](https://github.com/LAAS-HRI/mummer_integration/wiki/ontGUI)  : A graphical user interface to test ontologenius.

## Ontologies used
> Right-clic then 'view image' then zoom to read classes and properties name
#### Classes
<img src="https://raw.githubusercontent.com/LAAS-HRI/semantic_route_description/master/img/adream_mall_class.png"> 

#### Properties
<img src="https://raw.githubusercontent.com/LAAS-HRI/semantic_route_description/master/img/adream_mall_objectProperty.png"> 

[Semantic route planner](https://github.com/LAAS-HRI/mummer_integration/wiki/SemanticRoutePlanner)  and [Route description](https://github.com/LAAS-HRI/mummer_integration/wiki/RouteDescription)  : Ontologies are used for semantic route planning and route description.