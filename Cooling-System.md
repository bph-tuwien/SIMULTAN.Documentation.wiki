# Cooling System Structure for Simulation


## Exporter
To export, the user must select the SimulationParameter component which holds the configuration for the parameters, the cooling network from the network list and the ChillersChi ValueField from the ValueFields window.
After the selection, the export can be started from the "Tools" ribbon. 

## Exported Files

The exporter exports the following files: 

* info_in.xml -  Contains links to all other files and settings parameters
* verticies.csv - Contains all nodes of the network
* edges.csv -  Contains all edges of the network
* LoadProfile.csv - Contains the LoadProfile of all nodes which serve as a load (Verbraucher) in the cooling system
* chillers.csv - Stores nodes which serve as chillers in the network. 
* ChillersChi.csv - ""

## Component with settings (SimulationParameters)

To make a valid SimulationParameters component, the following parameters have to be added to the SimulationParameters component, with the exact same name as they are listed below. In addition the values of the parameters, depending on the type of the parameter, have to be added to the numerical value field of the parameter or to the textual field of the parameter (in th elist below this will be noted for each parameter). 

1. timeStep (number) - the amount of time between ticks in the simulation
2. endTime (text) - end date of the simulation
3. startTime (text) - start date of the simulation
4. supplyTemperature (number) - ""
5. outputFolder (text) - the output folder of the simulation
6. outputXML (text) - the output XML of the simulation
7. densityStart (number) - ""
8. roughnessLambdaStart (number) - ""
9. sectionPressureFL_start (number) - ""
10. sectionPressureRL_start (number) - ""


## Structure of the Network 

A cooling network represents a cooling system. The nodes can represent object and loads in the system. If a node has to represent a load in the system, a "Lastprofil" parameter has to be added to its´ assigned component, which has a ValueField set. 


### Nodes

* ID - unique identifier
* Benennung - the name of the node
* x_m - position x of the node
* y_m - position y of the node 
* z_m - position z of the node

Differnet kind of nodes: 

***
**Abzweigung*** - ""



***
**Kältezentrale**- ""

required parameters: 
* DW_max - ""
* GW_o - ""
* GW_u - ""
* kap - ""
* kap_Limit - ""
* Z_EP - ""
* Z_SP - ""
***
**Lastprofil** - These nodes represent the load in the network. 

required parameters: 
* Lastprofil - The lastporifl stores the load profile for the node. The Lastprofil has to have a ValueField asigned with exactly on column. 

***

### Edges

* ID - unique identifier 
* Benennung - the name of the edge 
* Typ - the type of the edge 
* von - Start node´s ID
* bis - End node´s ID
* von_Benennung - Start node´s name
* bis_Benennung - End node´s name
* Laenge_m - Length in meter
* (optional) d_i - ""
* (optional) s_1 - ""
* (optional) s_2 - ""
* (optional) Lambda_1 - ""
* (optional) Lambda_2 - ""
* (optional) Alpha_a - ""
* (optional) Alpha_i - ""
* (optional) n_k - ""
* (optional) Beta_k - ""
* (optional) v_k - ""
* (optional) Zeta - ""
* (optional) Anteil - ""

Differnet kind of edges: 

***

**Anschluss**
 Stores the weighting factor of a lastprofil. Has to be an incoming edge of the lastprofil node. 

required parameters: 
* Anteil - Stores numerical value of the weighting fator
***

**Leitung**
- ""

required parameters: 
* d_i - ""
* s_1 - ""
* s_2 - ""
* v_k - ""
* Alpha_a - ""
* Alpha_i - ""
* n_k - ""
* Beta_k - ""
* Lambda_1 - ""
* Lambda_2 - ""
* Zeta - ""
***
## ChillersChi


## ValueFields

**ChillersChi **- ""
**LoadProfile** - represents the load profile for a node. Has to be a table and it must only contain one column. 

 
