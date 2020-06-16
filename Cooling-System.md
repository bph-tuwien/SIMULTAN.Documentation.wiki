# Cooling System Structure for Simulation


## Exporter
To export, the user must select the SimulationParameter component which holds the configuration for the parameters, and an electrical grid from the network list. After the selection, the export can be started from the "Tools" ribbon. 

## Exported Files

The exporter exports the following files: 

* info_in.xml -  Contains links to all other files and settings parameters
* verticies.csv - Contains all nodes of the network
* edges.csv -  Contains all edges of the network
* LoadProfile.csv - Contains the LoadProfile of all nodes which serve as a load (Verbraucher) in the cooling system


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

* ID
* Benennung
* x_m
* y_m
* z_m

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
**Lastprofil** - ""

required parameters: 
* Lastprofil

***

### Edges

* ID
* Benennung
* Typ
* von
* bis
* von_Benennung
* bis_Benennung
* Laenge_m
* (optional) d_i
* (optional) s_1
* (optional) s_2
* (optional) Lambda_1
* (optional) Lambda_2
* (optional) Alpha_a
* (optional) Alpha_i
* (optional) n_k
* (optional) Beta_k
* (optional) v_k
* (optional) Zeta
* (optional) Anteil

Differnet kind of edges: 

***

**Anschluss**


required parameters: 
* Anteil
***

**Leitung**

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

## ValueField
The ValueField set has to comply the followings: 

* Is a Table
* Only has one column.  (If there is more columns in a reference ValueField for a node, the first column will be exported.) 


