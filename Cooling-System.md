# Cooling System Structure for Simulation


## Exporter
To export, the user must select the SimulationParameter component which holds the configuration for the parameters, and an electrical grid from the network list. After the selection, the export can be started from the "Tools" ribbon. 

## Exported Files

The exporter exports the following files: 

* info_in.xml -  Contains links to all other files and settings parameters
* verticies.csv - Contains all nodes of the network
* edges.csv -  Contains all edges of the network
* LoadProfile.csv - Contains the LoadProfile of all nodes which serve as a load (Verbraucher) in the electrical node


## Component with settings (SimulationParameters)

The following parameters has to be contianed in the "SimulationParameters" component. 

1. timeStep
2. endTime
3. startTime
4. supplyTemperature
5. outputFolder
6. outputXML
7. densityStart
8. roughnessLambdaStart
9. sectionPressureFL_start
10. sectionPressureRL_start


## Structure of the Network 

A cooling network represents a cooling system. The nodes can represent object and loads in the system. If a node has to represent a load in the system, a "Lastprofil" parameter has to be added to its´ assigned component, which has a ValueField set. 


### Nodes

* ID
* Benennung
* x_m
* y_m
* z_m




### Edges

* ID
* Benennung
* Typ
* von
* bis
* von_Benennung
* bis_Benennung
* Laenge_m
* d_i
* s_1
* s_2
* Lambda_1
* Lambda_2
* Alpha_a
* Alpha_i
* n_k
* Beta_k
* v_k
* Zeta
* Anteil


## ValueField
The ValueField set has to comply the followings: 

* Each node needs a value field with exactly one column. (If there is more columns in a reference ValueField for a node, the first column will be exported.) 


