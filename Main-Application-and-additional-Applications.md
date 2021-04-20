### **Component Builder**
The Component Builder ist the main application of the dataplatform simultan and holds the data model.
Only parts or the whole data model can be exported as CSV or XML-file and reused in other software.
[[First steps|New-User-Interface----Get-Started!]]
[[Neues Projekt|Ein-neues-Projekt-starten---Component-Builder]]

### **Geometry Viewer**
With this application the geometrical model is modelled. 
The model is defined by vertices, edges, faces, and volumes. 
Faces and volumes are being assigned to construction components or to volumes.
By activating the offset settings, the thickness of constructions is visible as well.
[[GeometryViewer How-To|GeometryViewer---How-to-Draw-Guide]]
[[Short Cuts |Short-Cuts]]

### **Site Planner**
This application is another 3D viewer, which visualises buildings as volumes only. The Site Planner contains the whole terrestrial globe, includes elevations and distortions. 
Before a building or map can be loaded into the site planner, geo-references has to be added. Buildings need to have at least 3 geo-reference (vertices with GPS-coordinates) which are added in the Geometry Viewer. For Geo-Maps it is useful to define more markers and give them GPS values. 
The Site Planner operates with the WGS84 GPS-system.
By activating the elevations, mountains and valleys are visible.


### **Excel-Tool Editor**
This tool provides a direct connection to an Excel-file. By setting specific rules (tool libraries) for components and paramaters, their values can be exported to the tool, the VBA-code in the Excel-Tool can be executed and calculated values can be written back into Simultan (Component Builder).
Tool libraries (rules) can be transferred from one to another Simultan project.

### **Network Editor**
This tool defines networks. 
Described in German here: [[Netzanalyse]]

### ** Value Editor**
Value tables, 3D value fields and functions fields can be created and edited with this tool. 
Parameters can be defined by a value pointer tt reused values of these elements.

### **Project Explorer**
Works like the usual explorer of comupters and laptops. It is basically a storage place to organise files (JPG, PGN, PDF, Excel-Files, Word-Files etc.) Sub-Files can be created as well. 
Components are also able to hold one or more references of files that are storaged in the project explorer. (f.e. the product data of a ventilation system --> Ventilations system = a component)