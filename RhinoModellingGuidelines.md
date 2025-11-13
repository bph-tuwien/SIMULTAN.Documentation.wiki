# Rhino Modeling Guidelines (Modellierleitfaden)

This article contains information about creating Rhino/Grasshopper documents that work with the SIMULTAN LoftConcept RhinoConnector Plugin and the management of Parametric Model Databases in a SIMULTAN project.

# Rhino/Grasshopper Models

A parametrized model consists of two files: A Rhino File (*.3dm) and a Grasshopper File (*.gh). *In the current version both files have to have the same name*

In order to identify which type of geometry is described by a Rhino/Grasshopper model, the Rhino file needs set the Key `GeometryType` in the Document User Text settings. (File > Properties > Document Properties > Document User Text). Supported values are `Vertex`, `Edge` and `Face`.

## Reference Geometry

The Rhino file has to contain geometry that is used to identify how the model should be mapped to the Simultan reference geometry. The reference geometry has to be placed on a layer called `Reference`.
The number of Breps expected on this layer depends on the type of geometric details and the number of adjacent faces.

The Rhino Files usually need to contain one Brep (must be planar with a single face) for each adjacent face. Please note that the orientation (direction of the normal vector) is important!
Each of the reference faces needs to specify a material tag to identify the same face over multiple models. The tag is specified as an Attribute User Text of the Brep (Properties > Attribute User Text) with key `AufbauTyp` and a user defined value. You can pick any value you like, but the values have to match at the border to the next model, e.g., when the reference surface in an edge detail is marked with AufbauTyp "AW", then the adjacent wall construction also has to be marked with "AW".

![AufbauTyp has to match between adjacent models](img/AufbauTyp.svg)


### Wall Construction (Face)

For wall constructions, exactly one Brep is expected on the reference layer. The Brep must consist of a single, planar face, but it can be positioned in any orientation. When evaluating wall constructions from
Simultan, a new boundary curve will be created on the reference layer which is in the same plane as the reference Brep and with the same orientation.

### Edge Details

For edge details, the number of Breps depends on the number of faces that intersect in this Edge. All Breps have to intersect on a single common line that has one vertex placed in the origin (0,0,0). This common line is used as orientation of the Edge.
For symmetric configurations where the orientation of several faces matters, the designer can mark Breps with the Attribute User Text `CheckNormal` and values either (`true` or `false`).

![Example Reference Geometry Configuration for an Edge](img/ReferenceGeometryEdge.svg)

### Corner Details (Vertices)

For corner details, the number of Breps depends on the number of faces that intersect in this corner. All Breps have to intersect at (0,0,0) which is used as position of the vertex. The breps also need to intersect in common lines depending on the configuration of edge details between them.

![Example Reference Geometry Configuration for a Vertex](img/ReferenceGeometryVertex.svg)

## Grasshopper Inputs/Outputs

There are three different types of Grasshopper parameters that can be used by the designer:

* Input Parameters (starting with `IN_`) are parameters that can be set by the user in Simultan through the material component. They are not used by the system, but allow the user to specify properties of the
construction. Examples are thicknesses of material, number of layers, distances between beams or variants of the construction.
* Reference Parameters (starting with `REF_`) are parameters that are set by Simultan and contain system information. Examples are the 2d orientations for repeating structures or the boundary Brep for wall constructions.
* Output Parameters (starting with `OUT_`) are parameters that are calculated by Grasshopper and should be transferred back to Simultan. Examples are the output geometry or construction properties like a U-value. * Please note that this feature has not been implemented yet except for output geometries*.

In case a parameter belongs to a specific reference geometry (which is the case for most material parameters in Edge and Corner details), the parameter needs to be named `IN_[NameOfBrep]_[NameOfParameter]`. Global parameters are just named `IN_[NameOfParameter]`.

### Geometry Outputs

Geometry outputs need to be Custom Preview Blocks (since these are the only blocks that support materials) and need to be name `OUT_[NameOfGeometry]`. This geometry is baked by simultan into an output layer and then read back.

A special type of output geometry are occluder geometries, which are used to mark regions in the model which are empty but need to be taken into account when calculating intersections between parts of constructions. Custom Preview Blocks which start with `OCC_` are backed and read back to Simultan for intersection calculations, but they are not converted to display geometry.

#### Geometry Lists

The other option is to provide a list of breps, names and colors (and optional per-geometry parameters) into an output cluster. The cluster has to have four inputs named 

 * `G` (Geometry): A list of Closed Breps,
 * `C` (Colors): A list of Colors,
 * `N` (Names): A list of strings
 * `O` (Occluder): A list of Closed Breps that is only used for intersections, but not copied to the output geometry. Useful to model air layers

The first three parameters need to contain the same number of items. Items with the same index belong together, e.g., C[0] is the color of G[0].

![](img/output_cluster.png)

Optionally, a forth input `P` (Parameters) can be provided with parameters for each geometry. The P parameter expects a Tree with a depth of two. The first path index is used to identify the geometry (index in G), the second index can be picked arbitrarily as long as the combination of the two indices is unique. Each leaf in the tree has to contain three elements in the following order:

 * [0]: The name of the parameter (GH_String)
 * [1]: The value of the parameter (one of GH_Number, GH_Integer, GH_String)
 * [2]: The unit of the parameter (GH_String)

An example for a valid parameter data structure could be
```
int geometryIdx = ...

GH_Structure<IGH_Goo> parameters = new GH_Structure<IGH_Goo>();
parameters.Append(new GH_String("X"), new GH_Path(geometryIdx, 0));
parameters.Append(new GH_Number(5.4), new GH_Path(geometryIdx, 0));
parameters.Append(new GH_String("m"), new GH_Path(geometryIdx, 0));

parameters.Append(new GH_String("Y"), new GH_Path(geometryIdx, 1));
parameters.Append(new GH_Integer(4), new GH_Path(geometryIdx, 1));
parameters.Append(new GH_String("kg"), new GH_Path(geometryIdx, 1));
```

### Reference/System Parameter

* `REF_UserMode` (Boolean): Always set to False by Simultan. This property may be used to enable/disable display items in Grasshopper which are useful for the designer but should not be read back.
* `REF_Wall` (Curve): Only available for Wall Constructions. Gets set to the boundary loop created by Simultan.
* `REF_Length` (Double): Only available for Edge Details. Gets set to the length of the Edge by Simultan.
* `REF_[NameOfReferenceSurface]_U` (Vector3): Direction of the U vector. See [UV Space for Repeating Structures](#uv-space-for-repeating-structures). Available for Corner and Edge Details.
* `REF_[NameOfReferenceSurface]_V` (Vector3): Direction of the V vector. See [UV Space for Repeating Structures](#uv-space-for-repeating-structures). Available for Corner and Edge Details.
* `REF_[NameOfReferenceSurface]_N` (Vector3): Direction of the N vector. See [UV Space for Repeating Structures](#uv-space-for-repeating-structures). Available for Corner and Edge Details.
* `REF_[NameOfReferenceSurface]_U0` (Double): U Value of the reference point. See [UV Space for Repeating Structures](#uv-space-for-repeating-structures). Available for Corner and Edge Details.
* `REF_[NameOfReferenceSurface]_V0` (Double): V Value of the reference point. See [UV Space for Repeating Structures](#uv-space-for-repeating-structures). Available for Corner and Edge Details.

## Defining Parameters

This Section describes the parameters for each type of geometry to receive from SIMULTAN to define the shape/size

### Faces

Faces are built starting from a polyline curve describing the boundary loop of the face (`REF_Wall`). The curve is defined in the plane defined by the reference surface with the normal matching the reference surface normal, the base-edge being mapped to the X axis, and the reference vertex being placed at 0,0,0.

### Edges

Edges receive the required length of the edge in SIMULTAN (`REF_Length`).

### Vertices

Vertices don't receive any special input since they are fully defined by a single point (which is given by the intersection of the reference faces).

## Supported Grasshopper primitives

### Double Parameter

* Primitive > Number (`GH_PersistentParam<GH_Number>`)
* Input > Number Slider (`GH_NumberSlider`)

### Integer Parameter

* Primitive > Integer (`GH_PersistentParam<GH_Integer>`)

### Boolean Parameter

* Primitive > Boolean (`GH_PersistentParam<GH_Boolean>`)
* Input > Boolean Toggle (`GH_BooleanToggle`)

### String Parameter

* Primitive > Text (`GH_PersistentParam<GH_String>`)

### Enum Parameter

* Input > Value List (`GH_ValueList`)

### Curve Parameter

*Used internally, no equivalent Simultan Parameter Type*

* Geometry > Curve (`Param_Curve`)

### Vector3 Parameter

*Used internally, no equivalent Simultan Parameter Type*

* Geometry > Vector (`Param_Vector`)

## UV Space for Repeating Structures

In order to get a consistent orientation for repeatable structures, each face in the Simultan model defines a 2D space with two orthogonal axis U and V. It is up to the designer how the directions are used in the Rhino files, for consistency reasons we suggest to use U as the direction in which repeating elements are repeated and V as the direction in which repeating elements are extruded.

In Simultan, the U direction is defined as the direction of the base edge of the face, while V is the cross product of the face normal (N) and the U direction.

![SIMULTAN UV Space](img/UVSpace.svg)

In addition, each face defines an origin in UV space by defining that the first vertex of the base edge is the origin with [U0, V0] = [0, 0].

### Walls

Wall constructions in Rhino use the UV space implicitly. The input curve is always oriented such that the U direction is the intersection of the reference face with the YZ plane, and N is mapped to the normal of the reference plane and V is mapped to the cross product of the two other mappings. The input curve is always positioned such that the UV space origin is placed at the origin of the Rhino Space.

### Edges/Corners

For the UV reference point of models, the U, V and N directions are provided in `REF_[NameOfReferenceSurface]_U`, `REF_[NameOfReferenceSurface]_V` and `REF_[NameOfReferenceSurface]_N` for each of the reference faces.

# Model Database

A model database consists of several different, parametrized Rhino/Grasshopper models. There are three different types of such models:

* Wall Construction: Describes everything that is attached to a SIMULTAN face. Those models are based on a boundary curve which is sent from SIMULTAN to Rhino.
* Edge Detail: Describes the intersection of two (or more) Wall Constructions at a fixed angle along a common edge. This means that for each combination of intersecting wall constructions and for each angle a separate
Rhino/Grasshopper model needs to be created. Edge details are solely based on the length of the edge
* Corner Detail: Describes the intersection of Wall Details and Edge Details in a single point. Similar to Edge Details, a Rhino/Grasshopper model needs to be drawn for each combination of adjacent walls.

Based on the Rhino/Grasshopper models, a json file needs to be created (or generated) which contains the meta-information for the models and serves as a common database. See [Database Structure](#database-structure) for details.

# Workflow Simultan/Rhino/Grasshopper

This section is to get an overall overview on how the interaction between Simultan and Rhino/Grasshopper is implemented.

Simultan identifies objects (components, files, ...) that belong to the Rhino/Grasshopper subsystem with Taxonomies. All relevant taxonomy entries are found in the `ParamModelDB` taxonomy.

In order to have Rhino/Grasshopper models available in SIMULTAN, the database file (*.json) needs to be referenced in the resources and the files needs to be tagged with the `ParamModelDB::PMB_Database` taxonomy entry. Adding a library through the SIMULTAN.ComponentBuilder is available in Tools > Import Library.

When designing a building based on parametrized models, the first step is to draw the reference geometry in Simultan. Each relevant wall or floor gets two components assigned: 
A model component (Slot: `ParamModelDB::PMB_Model`) and a material component (Slot: `ParamModelDB::PMB_Material`). The model component specifies which Rhino
and Grasshopper files should be used, while the material component specifies the parameters transferred to Grasshopper (or read back from Grasshopper). Assigning the components
is already implemented in the Rhino UI based on the loaded database and should not be done by the user manually.

Based on the decision of the wall materials, the same workflow of assigning components is repeated for edges and vertices.

When all constructions/details have been assigned, the detail geometry can be generated. When generating, Simultan processes vertices, edge and faces (base geometries) separately first and then merges the resulting geometry together. For each vertex/edge/face, Simultan opens the associated rhino and grasshopper file in the background. Then the transformation between the Rhino file and the Simultan geometry is calculated based on the reference geometry stored in the database. The material parameters are then writes to the Grasshopper document if they can be found there. Afterwards, the output geometry of Grasshopper is baked into Rhino and read back into Simultan. Simultan determines the correct translation, rotation, and mirroring of the generated geometry to be positioned according to the base geometry that was processed (for example, a corner vertex detail geometry needs to be positioned and rotated and sometimes mirrored to fit the Simultan reference geometry).

# LoftConcept specific Settings

## U-Value & U-Value Guessing

The U-Value has to be written into a double parameter named `OUT_U`. (There is no special handling, just a regular output parameter).
For the U-value guessing, the expected U-Value is available as double parameter with name `REF_ExpectedU`.
The guessed thickness for the insulation has to be in a parameter named `REF_UEstimatedD`.

## CLT Thickness & Guessing

Guessing for the thickness of the load bearing element is done similar to U value guessing by providing the estimated thickness in a double parameter `REF_StructEstimatedD`. In addition to the thickness, an option text parameter `REF_StructProduct` may be used to provide information about a specific material configuration or additional info about the product used for structural estimation.

There are several special inputs available that may be used in the estimation algorithm and are only available during structural estimation:

- `REF_StructBrandschutzklasse` which contains the expected fire protection class. Values:
  - `EI30 = 0`
  - `EI60 = 1`
  - `EI90 = 2`
- `REF_StructSchneelastzone` which describes in which snow region the building is located. Values:
  - `SNOWZONE_EISENSTADT = 0`
  - `SNOWZONE_SALZBURG   = 1`
  - `SNOWZONE_KUFSTEIN   = 2`
- `REF_StructLength`: The relevant length for the element. Usually, the height of walls or the span of ceilings/roofs
- `REF_StructLoad`: The design load to be considered (relevant for walls)

## OE3 Index

Calculation of the OE3 index has to be done in all Face constructions. Results are always given for a representative square meter of wall constructions and will be multiplied by the size during building calculation.

The expected outputs are `OUT_OE3-AP`, `OUT_OE3-GWP-total` and `OUT_OE3-PENTR`.

## Acoustics

For acoustics calculations, the following parameters have to be provided on each Face construction:

- `OUT_dR+`: Improvement of airborne sound insulation due to secondary (facing) construction in the receiving room
- `OUT_dR-`: Improvement of airborne sound insulation due to secondary (facing) construction in the source room
- `OUT_R-GB`: Sound reduction index of the base element
- `OUT_R`: Sound reduction index of the complete construction
- `OUT_dL+`: Impact sound reduction by screed (+)
- `OUT_dL-`: Impact sound reduction by suspended ceiling (-)
- `OUT_Lneq0`: Impact sound pressure level of the base slab
- `OUT_L`: Impact sound pressure level of the complete construction


## Faces

All Faces have to have `GeometryType = Face`

General Face Properties

 - `Gebäudeklasse_Min`: `<<int>>`, Range [1,5]
 - `Gebäudeklasse_Max`: `<<int>>`, Range [1,5]
 - `DisplayName`: `<<string>>` Name that is used instead of the filename
 - `Brandschutzbezeichnung`: `<<string>>` The sign used for the Brandschutzklasse. Either R or REI.

Variants are collected from Grasshopper input parameters. All Value List Input parameters named `IN_[SOMENAME]#VAR` are treated as variants. For example, Wall "AW_hl" and "AW_wdvs" both have the variant IN_Außen#VAR. AW_hl supports "Holz" und "nicht Brennbar", while AW_wdvs supports "WDVS". The user can than pick in the SIMULTAN UI between all three version and all Walls that match the selected type will be shown. If two walls should support the same variant, it is important to name the variants with the exact same name.

### Außenwand

 - `AufbauTyp`: `Außenwand`
 - `ParameterDickeAußendämmung`: `<<string>>`, Name of the Grasshopper parameter for the thickness of the outer insulation layer
 - `ParameterDickeTragend`: `<<string>>`, Name of the Grasshopper parameter for the thickness of the load bearing layer

### Innenwände (Innenwände, tragende Innenwände, Trennwände)

- `AufbauTyp`: `Innenwand`
- `ParameterDickeTragend`: `<<string>>`, Name of the Grasshopper parameter for the thickness of the load bearing layer

### Geschossdecke

- `AufbauTyp`: `Geschossdecke`
- `ParameterDickeTragend`: `<<string>>`, Name of the Grasshopper parameter for the thickness of the load bearing layer

### Dach

- `AufbauTyp`: `Dach`
- `ParameterDickeAußendämmung`: `<<string>>`, Name of the Grasshopper parameter for the thickness of the outer insulation layer
- `ParameterDickeTragend`: `<<string>>`, Name of the Grasshopper parameter for the thickness of the load bearing layer

### Böden/Fundament/Decke über Durchfahrt (everything where there is no Volume below)

- `AufbauTyp`: `Fundament`
- `ParameterDickeTragend`: `<<string>>`, Name of the Grasshopper parameter for the thickness of the load bearing layer
- `ParameterDickeAußendämmung`: `<<string>>`, Name of the Grasshopper parameter for the thickness of the outer insulation layer

## Edges

All Edges have to have `GeometryType = Edge`

General Edge Properties

 - `Gebäudeklasse_Min`: `<<int>>`, Range [1,5]
 - `Gebäudeklasse_Max`: `<<int>>`, Range [1,5]
 - `DisplayName`: `<<string>>` Name that is used instead of the filename

## Vertices

All Vertices have to have `GeometryType = Vertex`

General Edge Properties

 - `Gebäudeklasse_Min`: `<<int>>`, Range [1,5]
 - `Gebäudeklasse_Max`: `<<int>>`, Range [1,5]
 - `DisplayName`: `<<string>>` Name that is used instead of the filename


# Database Structure

The json database file has to contain the following top-level elements:

- `Models`: A collection of Models (see [Database Structure - Models](#models))
- `Author`: A string identifier for who wrote the database file

Example:

```
{
  "Models": [
   ],
  "Author": "TU Wien"
}
```

## Models

Each Model has the following attributes:

- `Name`: string containing a display name for the model
- `GeometryType`: string containing either `Face`, `Edge` or `Vertex`. Has to match the `GeometryType` in the document properties of the Rhino file
- `IsDefault`: Only relevant for edges and vertices. When set to True, this model is picked during automatic assignment of edge and vertex details, when set to False, the model is ignored.
- `IsGeneric`: When set to True, this model is used when the user has not assigned a construction detail manually. Only used on edges and vertices
- `RhinoFilePath`: Relative path to the Rhino file (*.3dm)
- `GrasshopperFilePath`: Relative path to the Grasshoppper file (*.gh)
- `InputParameters`: A list of input parameters contained in the file. See [Database Structure - Parameters](#parameters-database)
- `OutputParameters`: A list of output parameters contained in the file. See [Database Structure - Parameters](#parameters-database)
- `ReferenceGeometry` A list of reference geometry elements, see [Database Structure - Reference Geometry](#reference-geometry-database).
- `LoftConceptInfo`: Object with additional information for internal use by the Simultan UI

## Parameters (Database)

All parameter objects share the same structure but might have additional type specific properties. The common elements are:

- `ValueType`: Defines which type of value the parameter expects. See parameter specializations for the supported values
- `Name`: The display name of the parameter
- `ReferenceGeometryName`: Empty when stand-along parameter, contains the name of the reference geometry when attached to a reference geometry
- `ParameterType`: Integer specifying the type of parameter: `0`: Input, `1`: Output, `2`: Reference
- `FullName`: The full name of the parameter object in the Grasshopper file

### Double Parameter

`ValueType`: `Number`

Additional Properties:
- `DefaultValue`: Double containing the default value of this parameter

### Integer Parameter

`ValueType`: `Integer`

Additional Properties:
- `DefaultValue`: Integer containing the default value of this parameter

### String Parameter

`ValueType`: `Text`

Additional Properties:
- `DefaultValue`: String containing the default value of this parameter

### Boolean Parameter

`ValueType`: `Boolean`

Additional Properties:
- `DefaultValue`: Boolean containing the default value of this parameter

### Enum Parameter

`ValueType`: `Enum`

Additional Properties:
- `Options`: List of strings with the available values
- `DefaultValue`: String containing the default value of this parameter, must be one of the values listed in the Options list

### Curve Parameter

`ValueType`: `Curve`

No additional properties

### Vector Parameter

`ValueType`: `Vector`

No additional properties

### Point Parameter

`ValueType`: `Point`

No additional properties

## Reference Geometry (Database)

Contains either reference planes and/or reference edges. The type is discerned by the `Type` property

### Reference Planes

`Type`: `Plane`

Properties:
- `Name`: String name of the reference plane, as used by the parameters `ReferenceGeometryName` property
- `Normal`: The normal vector of the reference plane. Object containing
  - `X`: Double storing the X-value of the vector
  - `Y`: Double storing the Y-value of the vector
  - `Z`: Double storing the Z-value of the vector
- `Direction`: A second direction on the plane, pointing away from the intersection of the reference geometries (mostly relevant for edges). Object containing
  - `X`: Double storing the X-value of the vector
  - `Y`: Double storing the Y-value of the vector
  - `Z`: Double storing the Z-value of the vector
- `Tag`: String containing the material tag (AufbauTyp) of the reference plane. See [Reference Geometry](#reference-geometry)
- `CheckNormal`: Boolean. When set to False, the geometry may be mirrored during model evaluation

### Reference Edges

`Type`: `Edge`

Properties:
- `Direction`: Direction of the edge pointing away from the intersection of the reference geometries (or along the intersection in case of exactly two reference planes)
  - `X`: Double storing the X-value of the vector
  - `Y`: Double storing the Y-value of the vector
  - `Z`: Double storing the Z-value of the vector

## Example

<details>

```
{
  "Models": [
    {
      "Name": "Außenwand (Hinterlüftet)",
      "GeometryType": "Face",
      "IsDefault": false,
      "IsGeneric": false,
      "RhinoFilePath": ".\\Aussenwand_AW_hl_bis3.3dm",
      "GrasshopperFilePath": ".\\Aussenwand_AW_hl_bis3.gh",
      "InputParameters": [
        {
          "ValueType": "Enum",
          "Options": [
            "ohne Bekleidung",
            "mit Bekleidung",
            "Vorsatzschale (Holzlattung)",
            "Vorsatzschale (CD Profil)",
            "Vorsatzschale (Freistehend)"
          ],
          "DefaultValue": "Vorsatzschale (CD Profil)",
          "Name": "Innen",
          "ReferenceGeometryName": "",
          "ParameterType": 0,
          "FullName": "IN_Innen#VAR"
        },
        {
          "ValueType": "Number",
          "DefaultValue": 0.1,
          "Name": "Brettsperrholz",
          "ReferenceGeometryName": "",
          "ParameterType": 0,
          "FullName": "IN_Brettsperrholz"
        }
      ],
      "OutputParameters": [
        {
          "ValueType": "Number",
          "DefaultValue": 0.14,
          "Name": "U",
          "ReferenceGeometryName": "",
          "ParameterType": 1,
          "FullName": "OUT_U"
        }
      ],
      "ReferenceGeometry": [
        {
          "Type": "Plane",
          "Name": "Wand",
          "Normal": {
            "X": 0,
            "Y": -1,
            "Z": 0
          },
          "Direction": {
            "X": 0,
            "Y": 0,
            "Z": 0
          },
          "Tag": "AW_hl_bis3",
          "CheckNormal": true
        }
      ],
    }
  ],
  "Author": "TU Wien"
}
```
</details>

<pre>
















</pre>
