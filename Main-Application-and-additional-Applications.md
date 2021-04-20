### **Component Builder**
The Component Builder is the main application of the data-platform Simultan and holds the data model.<br /> 
Only parts as well as the whole data model can be exported as CSV or XML-file and reused in other software.<br /> 
More details can be found here: [[First steps|New-User-Interface----Get-Started!]] & [[Neues Projekt|Ein-neues-Projekt-starten---Component-Builder]]

### **Geometry Viewer**
With this application the geometrical model is built. <br /> 
The model is defined by vertices, edges, faces, and volumes. <br /> 
Faces and volumes are being assigned to construction components or to volumes.<br /> 
By activating the offset settings, the thickness of constructions is visible.<br /> 
More details can be found here: [[GeometryViewer How-To|GeometryViewer---How-to-Draw-Guide]] & [[Short Cuts |Short-Cuts]]

### **Site Planner**
This application is another 3D viewer, which visualises buildings as volumes only. The Site Planner contains the whole terrestrial globe, including elevations and distortions. The Site Planner operates with the WGS84 GPS-system.<br /> 
Before a building or Geo-Maps can be loaded into the Site Planner, geo-references has to be added. Buildings need to have at least 3 geo-referenced vertices (GPS-coordinates and hights) which is done in the Geometry Viewer. For Geo-Maps it is useful to define more geo-references markers (without adding heights. <br /> 
By activating the elevations, mountains and valleys are visible.


### **Excel-Tool Editor**
This tool provides a direct connection to an Excel-file. By setting specific rules (tool libraries) for components and paramaters, their values can be exported to the tool, the VBA-code in the Excel-Tool can be executed. According to certain rules calculated values can be written back into Simultan (Component Builder).<br /> 
Tool libraries (rules) can be transferred from one to another Simultan project.

### **Network Editor**
This tool defines networks. <br /> 
More details in German can be found here: [[Netzanalyse]]

### **Value Editor**
Value tables, 3D value fields and functions fields can be created and edited with this tool. <br /> 
Parameters can be defined by a value pointer tt reused values of these elements.

### **Project Explorer**
Works like the usual explorer of comupters and laptops. It is basically a storage place to organise files (JPG, PGN, PDF, Excel-Files, Word-Files etc.) <br /> 
Sub-Files can be created as well. <br /> 
Components are also able to hold one or more references of files that are storaged in the project explorer. (f.e. the product data of a ventilation system --> ventilations system = a component)