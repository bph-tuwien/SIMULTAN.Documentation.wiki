# IDA ICE Simulation Schedule Export

With the ida ice exporter the user is capable to export Schedule-Data for objects made in IDA-ICE. To do so the user has to set up the simulation project in IDA ICE. After the initialization of the porject in IDA ICE an ".idm" file is created which stores the simulation parameters. The exporter uses this file to overwrite the Schedule-Data for the simulation. 


## Configuration Component 
The configuration has to comply to the following rules: 
* Has to be named: "config"
* Has to have a parameter assigned named: "Innere Last"
* The aforemnetioned parameters has to have  a value field assigned which is a table. This table stores the values for the simulation. 

## Shcedule - ValueField 
* Has to have numbers in the row headers, which will serve as the time steps in the simulation
* The column headers has to be named as the target object in the simulation. 
* Values have to be numbers in the cells. 