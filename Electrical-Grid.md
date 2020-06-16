# Electrical Grid Structure for Simulation
Electrical grid and the related simulation require some structural rules. In the following these prerequisites will be introduced.

# Exporter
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

1. TimeStep (number) - the amount of time between ticks in the simulation
2. StartTime (text) - start date of the simulation
3. EndTime  (text) - end date of the simulation
4. CosPhi (number) -
5. outputFolder  (text) - the output folder of the simulation
6. outputXML  (text) - the output XML of the simulation


# Structure of the Network 

The following rules have to be addressed: 
* Each node and edge has to have a component assigned
* An "Objekt" node with “Lasptrofil” parameter has to have an incoming edge with an "Anteil" parameter 



## Nodes
In the network nodes represent different kind of objects in the electrical grid. In the following enumeration of these different kind of nodes and related requirements will be listed. 

Some of the parameters are automatically generated when a node is added to the network. The others which hss to be added by the user marked as (optional) in the list.  

* ID - Unique identifier 
* Benennung - The name of the node
* Type  - Type of the node
* position (x, y, z) - Position of the node
* (optional) Nennleistung_VA
* (optional) Einspeisung

In the following the different kind of nodes (bold name) in the elctrical grid will be listed: 


***

 **Objekt**
These are the loads in the electrical grid.  Exporter exports the load values of the nodes in an aggreageted form, meaning that if there is more nodes with "Lasptprofil" parameter, in a network or in a subnetwork, the values of those nodes will be aggregated. Aggregation happens with a weight factor "Anteil", which has to be added to the incoming edge of the node. 

required parameter:
* Lastprofil - parameter representing the load profile of the “Objekt” node
* Nodes with a parameter "Latprofil" have to have an incoming edge with "Anteil" parameter 

***
**Summenlastprofil**
A technical node, which serve the start node of edges going to "Objekt"(s) with the "Anteil" parameter.
***
**Trafo**
""
required parameter:
* Nennleistung_VA (if there is no parameter Nennleistung_VA, the exporter exports 0) 
***
**Umspannwerk**
""

required parameter:
* Einspeisung -  "" 
***
**Station**
""
***




## Edges

Edges are serving as connection (cables) in the electrical grid with different properties. Some of the parameters are automatically generated when a node is added to the network. The others which hss to be added by the user marked as (optional) in the list.  

* ID - Unique identifier 
* Benennung - The name of the node
* Type - Type of the node
* von - Start node´s ID 
* bis - End node´s ID
* von_Benennung - Start node´s name
* bis_Benennung - End node´s name 
* Nennquerschnitt_mm2 - Nominal cross section in mm
* Laenge_m - Length in meter
* Kabeltyp_1_Cu_2_Al - Type of the cable
* Zustand - ""
* Anteil - ""
* (optional) Nennquerschnitt_mm2 - Nominal cross section in mm
* (optional) Laenge_m - Length in meter
* (optional) Kabeltyp_1_Cu_2_Al - Type of the cable
* (optional) Zustand - ""
* (optional) Anteil - ""



***
**Anschluss** - ""

required parameter:
* Anteil - ""

***
**Leitung** - ""

required parameter:

* Leitungsmaterial -
* Nennquerschnitt -
* Zustand -


***
**Zuordnung** - ""
***

## ValueField
One “ValueField” is representing the Load of an object (node in the network). Each node which serves as a load in the electrical network needs one and only one “ValueField”. 
The value field has to comply to the followings: 
* Is a Table
* Only has one column. 



