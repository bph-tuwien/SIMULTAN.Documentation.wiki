# Files

* info_in.xml - Contains links to all other files and settings parameters
* vertices.csv - Contains all nodes of the network
* edges.csv - Contains all edges of the network
* load.csv - CSV File from a BigTable without Units (atm, user has to make sure it contains the correct data)
* tempIncrease.csv - CSV File from a BigTable without Units (atm, user has to make sure it contains the correct data)
* collectorTemp.csv - CSV File from a BigTable without Units (atm, user has to make sure it contains the correct data)
* chillerChi.csv - CSV File from a BigTable without Units (atm, user has to make sure it contains the correct data)
* chillers.csv - CSV File from a BigTable without Units (atm, user has to make sure it contains the correct data)

### Component with Settings

Identify: TopLevel Component with Name "KälteSimulation"

* Parameter			Description
* Lastprofile			Link to the Load ValueField
* Temperaturspreizungen		Link to the tempIncrease ValueField
* KollektorTemperaturen		Link to the collectorTemp ValueField
* ErzeugerAnteile			Link to the chillerChi ValueField
* ErzeugerParameter		Link to the chillers ValueField
* TimeStep			double (see info.xml)
* StartTime			string (see info.xml)
* EndTime				string (see info.xml)
* Vorlauftemperatur		double (see info.xml)
* Rohreibung_Lambda_Start		double (see info.xml)
* Dichte_Start			double (see info.xml)
* Strangdruck_VL_Start		double (see info.xml)
* Strangdruck_RL_Start		double (see info.xml)

## info_in.xml

See reference input file for structure

```
SimulationParameters
<TimeStep Unit="minutes">	from Settings-Component Parameter "TimeStep"
<StartTime Unit="datetime">	from Settings-Component Parameter "StartTime"
<EndTime Unit="datetime">	from Settings-Component Parameter "StartTime"
<Vorlauftemperatur>		from Settings-Component Parameter "Vorlauftemperatur"
<Rohreibung_Lambda_Start>	from Settings-Component Parameter "Rohreibung_Lambda_Start"
<Dichte_Start>			from Settings-Component Parameter "Dichte_Start"
<Strangdruck_VL_Start>		from Settings-Component Parameter "Strangdruck_VL_Start"
<Strangdruck_RL_Start>		from Settings-Component Parameter "Strangdruck_RL_Start"
```

```
SimulationFiles
    Contains pathes to all other files, pathes are relative to this file
```

## vertices.csv

```
Column	ColumnName	Type	Description							IsUnique	Format
0	VertexID	int64	ID of Component Instance (Geometric Relationship)		TRUE
1	NodeName	string	FlNetNode.Name							TRUE		1 letter + 2 digits, 
2	Type		string	Component.Name							FALSE
3	X		double	Vertex.X (or GeometricRelationship.Position)			FALSE
4	Y		double	Vertex.Y (or GeometricRelationship.Position)			FALSE
5	Z		double	Vertex.Z (or GeometricRelationship.Position)			FALSE
```

### edges.csv

```
Column	ColumnName	Type	Description								IsUnique	Format
0	EdgeID		int64	ID of Component Instance (Geometric Relationship)			TRUE
1	Type		string	Component.Name								FALSE
2	NodeName	string	FlNetNode.Name								TRUE		1 letter + 2 digits, 
3	Source		int64	References Vertex Table	(VertexID)					FALSE		
4	Target		int64	References Vertex Table	(VertexID)					FALSE
5	SourceName	string	References Vertex Table (NodeName)					FALSE
6	TargetName	string	References Vertex Table (NodeName)					FALSE
7	Length		double	Polyline Lenght (m) (TODO Galina)					FALSE
8	d_i		double	Instance Parameter "d_i"						FALSE
9	s_1		double	Instance Parmeter "s_1"							FALSE
10	s_2		double	Instance Parmeter "s_2"							FALSE
11	λ_1		double	Instance Parameter "λ_1"						FALSE
12	λ_2		double	Instance Parameter "λ_2"						FALSE
13	α_a		double	Instance Parameter "α_a"						FALSE
14	α_i		double	Instance Parameter "α_i"						FALSE
15	n_k		double	Instance Parameter "n_k"						FALSE
16	β_k		double	Instance Parameter "β_k"						FALSE
17	v_k		double	Instance Parameter "v_k"						FALSE
18	ζ		double	Instance Parameter "ζ"							FALSE
19	Anteil		double	Instance Parameter "Anteil"						FALSE
```

# Requested Simulation Improvements

- Vertex Table, Column NodeName should not be unique, may be empty.
- Edge/Vertex Type should be integer, requires list with available values
- Exchange column 1 and 2 in Edges
- All ValueField exports should contain IDs instead of Names
- Consistent Language and capitalization in all files (especially info_in.xml)

# Internal Improvements
- Instance Parameter with ValueFields