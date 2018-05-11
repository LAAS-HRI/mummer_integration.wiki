For the integration session, we have designed a simulation of a mall in order to test and integrate our components, this simulation contains two different models : 
* The geometric model, provided by a 3D model and used with [Underworlds](https://github.com/underworlds-robot/underworlds)
* The semantic model, provided by an OWL file and used with [Ontologenius](https://github.com/sarthou/ontologenius)

The shops available in these two representations are:

|Name              |Full name          |Type           |
|------------------|-------------------|---------------|
|atm_1             |                   |atm            |
|atm_2             |                   |atm            |
|daddys_diner      |Daddy's Diner      |restaurant     |
|gina              |Gina Tricot        |clothing store |
|h_m               |Hennes & Mauritz   |clothing store |
|ilopilleri        |Kahvila Ilopilleri |restaurant     |
|intersport        |Intersport         |clothing store |
|linkosuo          |Café Linkosuo      |restaurant     |
|marco_polo        |Marco Polo         |clothing store |
|marimekko_outlet  |Marimekko Outlet   |clothing store |
|pancho_villa      |Pancho Villa       |restaurant     |
|reima             |Reima              |clothing store |
|starbucks         |starbucks          |restaurant     |
|thai_papaya       |Thai Papaya        |restaurant     |
|zizzi             |Zizzi              |clothing store |
|burger_king       |burger king        |restaurant     |
|hairstore         |hairstore          |hairdresser    |
|hiustalo          |CM Hiustalo        |hairdresser    |
|funpark           |funpark            |amusement park |

The geometric model contains the 3D meshes of the ADREAM mall first floor :
![geometric_model](https://github.com/LAAS-HRI/mummer_integration/blob/master/img/adream_env.png)

The semantic model contains the representation of the ADREAM mall for first and second floor :
![semantic_model](https://github.com/LAAS-HRI/mummer_integration/blob/master/img/adream_semantic_gf.png)
![semantic_model](https://github.com/LAAS-HRI/mummer_integration/blob/master/img/adream_semantic_ff.png)