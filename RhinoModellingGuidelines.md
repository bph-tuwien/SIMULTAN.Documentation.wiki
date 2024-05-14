# Model Database

A model database consists of several different, parametrized Rhino/Grasshopper models. There are three different types of such models:

* Wall Constructions: Describe everything that is attached to a SIMULTAN face. Those models are based on a boundary curve which is sent from SIMULTAN to Rhino.
* Edge Details: Describe the intersection of two (or more) Wall Constructions at a fixed angle along a common edge. This means that for each combination of intersecting wall constructions and for each angle an separate
Rhino/Grasshopper model needs to be created. Edge details are solely based on the length of the edge
* Corner Details: Describe the intersection of Wall Details and Edge Details in a single point. Similar to Edge Details, a Rhino/Grasshopper model needs to be drawn for each combination of adjacent walls.

Based on the Rhino/Grasshopper models, a json file needs to be created (or generated) which contains the meta-information for the models and serves as a common database. See [Database Structure] for details.

# Workflow Simultan/Rhino/Grasshopper

This section is to get an overall overview on how the interaction between Simultan and Rhino/Grasshopper is implemented.

Simultan identifies objects (components, files, ...) that belong to the Rhino/Grasshopper subsystem with Taxonomies. All relevant taxonomy entries are found in the `ParamModelDB` taxonomy.

In order to have Rhino/Grasshopper models available in SIMULTAN, the database file (*.json) needs to be referenced in the resources and the files needs to be tagged with the `ParamModelDB::PMB_Database` taxonomy entry.

When designing a building based on parametrized models, the first step is to draw the reference geometry in Simultan. Each relevant wall or floor gets two components assigned: 
A model component (Slot: `ParamModelDB::PMB_Model`) and a material component (Slot: `ParamModelDB::PMB_Material`). The model component specifies which Rhino
and Grasshopper files should be used, while the material component specifies the parameters transferred to Grasshopper (or read back from Grasshopper). Assigning the components
is already implemented in the Rhino UI based on the loaded database and should not be done by the user manually.

Based on the decision of the wall materials, the same workflow of assigning components is repeated for edges and vertices.

After everything is referenced, the detail geometry can be generated. When generating, Simultan processes vertices, edge and faces (base geometries) separately first and then merges the resulting geometry together. For each base geometry, Simultan opens the associated rhino and grasshopper file in the background. Then the transformation between the Rhino file and the Simultan geometry is calculated
based on the reference geometry stored in the database. The material parameters are then writes to the Grasshopper document if they can be found there. Afterwards, the output geometry of Grasshopper is baked into Rhino and read back into Simultan. Simultan then determines the correct translation, rotation, and mirroring of the generated geometry to be positioned according to the base geometry that was processed (for example, a corner vertex detail geometry needs to be positioned and rotated and sometimes mirrored to fit the Simultan reference geometry).