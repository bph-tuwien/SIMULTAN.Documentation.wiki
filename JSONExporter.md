# Overview

Description of the struture of the JSONExporter. The top level object of the exported JSON is

# <a name="Usage"> Usage

The JSON exporter can export the contained SimComponents, SimNetworks and their SimParameters, and the instanes  
and placements of the components with the InstanceParameters included. The exporter does not export SimFLowNetworks and Geometry.
A JSON schema is also exported during the export, to the same folder as the target of the export.

### <a name="ExportAll"> Export All

Export All exports all the SimNetworks and Components in the project.
![](JSONExporter/ExportAll.PNG)

### <a name="Export Selected Network(s)"> Export Selected Network(s)

Export Selected Networks, only exports the selected SimNetworks, and all the SimComponents which are assigned to any element of any of the selected SimNetworks.

![](JSONExporter/ExportSelected.PNG)

![](JSONExporter/ExportSelected2.PNG)

# <a name="project"> Project

The project s the root element of the JSON containing the exported components and networks.

```javascript
{
	"globalId": "6a156501-0cec-411d-ba1b-728221cc8520", -  Unique ID - this identifies the project
	"fileVersion": "10", - Version of the File
	"components": [], - The exported components,
	"simNetworks": [],  - Exported SimNetworks
}
```

# <a name="components"> Components

Descirption of exporter properties of a SimComponent:

```javascript
{
	"id": 66, - ID
	"name": "New Component", - Name
	"description": "", - The description
	"instanceType": "SimNetworkBlock", - Instance Type
	"currentSlot": "Undefined Slot", - Slot
	"components": [], - Subcomponents,
	"parameters": [], - Contained Parameters
	"instances": [], - Instances of the Component
}
```

# <a name="parameters"> Parameters

There are 5 parameter type deifined in SIMULTAN;

- SimDuobleParameter - for haveing a double value
- SimIntegerParameter - having an integer value
- SimStringParameter - having a string value
- SimBoolParameter - having a bool value
- SimEnumparameter - having a string value but limited by a set of possible values

## <a name="SimDoubleParameter"> SimDoubleParameter

Value is an double. Unit is a string, can be used to determine the unit of the value.
valueMax is the maximum possible value, valueMin is the minimum. In JSON these limits are not enforced.

Example:

```javascript
{
	"unit": "",
	"valueMax": "444.00000000", -
	"valueMin": "-∞",
	"type": "Double",
	"id": 67,
	"name": "DoubleParaeter",
	"category": "None",
	"isAutomaticallyGenerated": false,
	"description": "Description",
	"value": "32.43440000"
},
```

## <a name="SimIntegerParameter"> SimIntegerParameter

Value is an integer. Unit is a string, can be used to determine the unit of the value

Example:

```javascript
{
	"unit": "",
	"valueMax": "555",
	"valueMin": "-2147483648",
	"type": "Integer",
	"id": 69,
	"name": "IntegerParameter",
	"category": "None",
	"isAutomaticallyGenerated": false,
	"description": "Description",
	"value": "444"
},
```

## <a name="SimStirngParameter"> SimStirngParameter

Value is a string

Example:

```javascript
{
	"type": "String",
	"id": 68,
	"name": "StringParameter",
	"category": "None",
	"isAutomaticallyGenerated": false,
	"description": "Description",
	"value": "String Parameter Value"
},
```

## <a name="SimBoolParameter"> SimBoolParameter

Value is a boolean, 1 for true 0 for false

Example:

```javascript
{
	"type": "Boolean",
	"id": 70,
	"name": "BoolParameter",
	"category": "None",
	"isAutomaticallyGenerated": false,
	"description": "Description",
	"value": "1"                   - 1 for true  0 for false
},
```

## <a name="SimEnumParameter"> SimEnumParameter

Holds a string value which is an enumeration value. The posible values are exported in the "items" property of the object.

Example:

```javascript
{
	"items": [
		"Value 1 ",
		"Ohter Value"
	],                     - Enum values
	"type": "Enum",
	"id": 75,
	"name": "New Parameter ",
	"category": "None",
	"isAutomaticallyGenerated": false,
	"description": "",
	"value": "Value 1 "
}
```

# <a name="simnetworkinstances"> Instances

The instances of the component can be instanceType:

- None
- Entity3D
- GeometricVolume
- GeometricSurface
- AttributesFace
- NetworkNode
- NetworkEdge
- Group
- BuiltStructure
- InPort
- OutPort
- AttributesEdge
- AttributesPoint
- SimNetworkBlock

<strong> placements </strong> contains the different placements of the instance. An instance can be placed in differnet networks, geometries etc..
<strong>instanceParameters </strong> contain the instance-specific values for parameters in the component.
The "key" reference the specific parameter.

```javascript
{
	"placements": [
	{
			"networkId": 76,
			"networkElementId": 77,
			"type": "SimInstancePlacementSimNetwork"
		}
	],
	"instanceType": "SimNetworkBlock",
	"name": "SimNetwork Placement Block",
	"id": 78,
	"instanceSize": {
		"min": "0,0,0",
		"max": "1,1,1"
	},
	"instanceRotation": "Identity",
	"instanceParameters": [
		{
			"key": 67,
			"value": "32.43440000"
		},
		{
			"key": 68,
			"value": "String Parameter Value"
		},
		{
			"key": 69,
			"value": "444"
		},
		{
			"key": 70,
			"value": "1"
		}
	]
}
```

# <a name="SimInstancePlacementSimNetwork"> SimNetworks

Placement in either a SimNetworkPort or a SimNetworkBlock

```javascript
{
	"networkId": 76,
	"networkElementId": 81,
	"type": "SimInstancePlacementSimNetwork"
}
```

# <a name="SimInstancePlacementGeometry"> SimNetworks

Placemnt either in a Volume, or Face.

```javascript
{
		"fileId": 0,
		"geometryId": 36,
		"type": "SimInstancePlacementGeometry"
}
```

# <a name="SimInstancePlacementNetwork"> SimNetworks

Placement in either a SimFlowNetworkEdge or a SimNetworkNode.
This is an obsolete placement.

```javascript
{
	"networkId": 76,
	"networkElementId": 77,
	"type": "SimInstancePlacementNetwork"
}
```

# <a name="simnetworks"> SimNetworks

Simnetworks contain the different networks exported. Each SimNetwork contains it´s subnetworks, contained blocks (also known as nodes),
the connectors between ports, and a SimNetwork can also have arbitrary number of ports just like a SimNetworkBlock. SimNetwork can also be a subnetwork.
The position tells the relative position of the SimNetwork on the canvas in SIMULTAN. The Position of a root SimNetwork always will be 0,0.

```javascript
{
	"subnetworks": [],
	"blocks": [
		{
			"ports": [
				{
					"id": 81,
					"name": "In Port",
					"color": "#FFA9A9A9",
					"portType": "Input"
				}
			],
			"id": 77,
			"name": "Block",
			"color": "#FFA9A9A9",
			"position": "745,205"
		},
		{
			"ports": [
				{
					"id": 80,
					"name": "Out Port",
					"color": "#FFA9A9A9",
					"portType": "Output"
				}
			],
			"id": 79,
			"name": "Block (1)",
			"color": "#FFA9A9A9",
			"position": "326,156"
		}
	],
	"connectors": [
		{
			"source": 80,
			"target": 81,
			"color": "#FFA9A9A9"
		}
	],
	"ports": [],
	"id": 76,
	"name": "SimNetwork",
	"color": "#FFA9A9A9",
	"position": "0,0"
}
```

# <a name="simnetworkblocks"> SimNetworkPorts

```javascript
{
	"id": 80,
	"name": "Out Port",
	"color": "#FFA9A9A9",
	"portType": "Output"
}
```

# <a name="simnetworkblocks"> SimNetworkBlocks

SimNetworkBlock is part of the network. Can have components assigned.
Whenever a component is assigned, the assingemnt relation can be found in the Instances of the Component with instanceType: "SimNetworkBlock"

```javascript
{
	"ports": [
		{
			"id": 81,
			"name": "In Port",
			"color": "#FFA9A9A9",
			"portType": "Input"
		}
	],
	"id": 77,
	"name": "Block",
	"color": "#FFA9A9A9",
	"position": "745,205"
},
```

# <a name="simnetworkconnectors"> SimNetworkConnectors

```javascript
{
	"source": 80,
	"target": 81,
	"color": "#FFA9A9A9"
}
```
