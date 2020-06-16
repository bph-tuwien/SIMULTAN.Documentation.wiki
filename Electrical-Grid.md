# Electrical Grid Structure for Simulation
Electrical grid and the related simulation require some structural rules. In the following these prerequisites will be introduced.

## Exporter
To export, the user must select the SimulationParameter component which holds the configuration for the parameters, and an electrical grid from the network list. After the selection, the export can be started from the "Tools" ribbon. 

## Exported Files

The exporter exports the following files: 

* info_in.xml -  Contains links to all other files and settings parameters
* verticies.csv - Contains all nodes of the network
* edges.csv -  Contains all edges of the network
* LoadProfile.csv - Contains the LoadProfile of all nodes which serve as a load (Verbraucher) in the electrical node


## Component with settings (SimulationParameters)
To make a valid SimulationParameters component, the following parameters have to be added to the SimulationParameters component, with the exact same name as they are listed below. In addition the values of the parameters, depending on the type of the parameter, have to be added to the numerical value field of the parameter or to the textual field of the parameter (in th elist below this will be noted for each parameter). 

The following parameters have to be defined in the SimulationParameters:

1. TimeStep (value) - the amount of time between ticks in the simulation. Maps to 
2. StartTime (textual) - start date of the simulation
3. EndTime  (textual) - end date of the simulation
4. CosPhi (value) -
5. outputFolder  (textual) - the output folder of the simulation
6. outputXML  (textual) - the output XML of the simulation


## Structure of the Network 

LoadProfile - If a network or subnetwork contains at least one node with a parameter named "Lastprofil" and has its´ ValueField selected will be exported as a loadprofile. There has to be an incoming edge to that network node, which has parameter called "Anteil" assigned (a component assigned which has the paramter) the value of the "Anteil" parameter will 
serve as the weighting factor. In addiiton the folowung rules have to be addressed: 
* Each node and edge has to have a component assigned
* Nodes with a parameter "Latprofil" have to have an incoming edge with "Anteil" parameter 


### Nodes




### Edges


## ValueField
One valueField is representing the Load of an object (node in the network). Each node which serves as a load in the electrical network needs one and only one valuefield. 
The value field has to comply to the followings: 
1. Is a Table
2. Only has one column. 



