* 1) Define your Materials 
* 2) Define your Layers
* 3) Define your Wall Structure

* You can import the materials, layers or wall structures and their parameters from other files

# **Define your Materials**
* You can import from other projects or from excel-files.
* First: add a new component and choose the option material.
* Then add parameters from the excel-sheet. Or create new ones.

# **Define your Layers**
* Add a new component and choose the option layer.
* To add different parameters you can easily go to the field "Berechnen" and then click the CIC button. Then choose the component with all the parameters (material component) and that one without (layer component). You can just copy all parameters from one component to the other one. 
* add a new parameter and add the thickness for the layer "Schicht"
* add a new calculation --> R = d/y --> and choose the right parameters as variables.
* _make reference/connection_ to one the material itself --> select your material component, click it with the right mouse button --> drag it to the layer component and drop it here. Then there should appear a new window saying to create a new reference.

# **Define your Wall Structure**
* Add a new component and choose the option structure "Aufbau"
* add new parameter for Rse, Rsi, U Value and TotalThickness
* make a sub component by selecting your layer components, click it with the left mouse button --> drag it to the structure component and drop it here. Then there should appear a new window saying to create a sub component.
* after adding all the layers, add calculations for the total thickness and U value.
* add first calculation for total thickness: d1+d2+d3+... --> then select the thickness of each layer for the "in"-variables --> for the "out"-variable select the TotalTickness
* add second calculation for the U value --> Rse+R1+R2+R3+...+Rsi --> select the R parameter of each layer for the "in"-variables --> for the "out"-variable select the U value
* then end all the editing of the component 
* go to the field "Berechnen" and click the button "Komponente neu berechnen" to recalculate the whole component
*make sure that the button next to the description of the wall structure is on "begrenzend" with is defining rooms.
