### 0.4.15

Bugfixes:
 * SIM-2962: Fixed crash when extruding geometry caused by wrong color assignments

***

### 0.4.14

Bugfixes:
  * SIM-2959: Fixed aggregation (again!)

***

### 0.4.13

New Features:
 * API: Several convenience methods for searching component trees
 * The coloring logic for SimNetworks has been modified: The ports should get their parent element's (SimNetwork or SimNetworkBlock) color whenever they are created.  When the color of the parent is updated, the port should get the parent's color if the port's color is the same as the color of the block. 

Bugfixes:
 * SIM-2935: Fixed a problem where the user wasn't able to delete the port of a network when a geometry was assigned
 * SIM-2936: Network geometry now saves it's positioning and size correctly
 * SIM-2941: Connections between a static and dynamic ports are now updated according to the repositioning of the static port by it's parameters (instance and parameter parameter)
 * SIM-2942: Connectors between static and dynamic blocks are now created properly whenever the geometry is opened, and a new connector is added
 * SIM-2943: Fixed problem with the rotate method when the axis and the view direction were orthogonal
 * SIM-2944: X,Y,Z parameters in static ports are now also update from the changes to the instance parameters
 * SIM-2948, SIM-2953: Fixed a problem where the network geometry wasn't updated when adding a subnetwork.
 * SIM-2949: Fixed crash in the split method when colors weren't set up correctly
 * SIM-2952: Fixed that deleting a Subnetwork did not update the geometry
 * SIM-2954: Fixed wrong geometry when a Subnetwork has a connection to another element via ports only from "one side"
 * SIM-2955: Fixed problem where the geometry wasn't updated instantly when a connection between static ports were added

***

### 0.4.12

Bugfixes:
 * SIM-2928: Fixed crash with reevaluation of commands while closing a project

***

### 0.4.11

Bugfixes:
  * SIM-2911: Generate components for ports when a component is assigned to a SimNetworkBlock
  * SIM-2912: Fixed some missing ports after adding components to a SimNetworkBlock
  * SIM-2913: Fixed wrong parameter search for ValueMapping in the GeometryViewer
  * SIM-2915: Fixed problem with CSV importer when the file is opened in Excel
  * SIM-2917: Fixed problem with deleting instances from the InstanceViewer

***

### 0.4.10

Bugfixes:
  * SIM-2910: Fixed a crash when trying to connect two volumes

***

### 0.4.9

Bugfixes:
  * SIM-2908: Crash when filtering taxonomies which have their description set to Null

***

### 0.4.8

Bugfixes:
 * SIM-2906: Fixed crash when assigning Face sources to components attached to other geometries
 * SIM-2907: Fixed most (but not all) wrong error messages with referencing parameters

***

### 0.4.7

Bugfixes:
 * SIM-2874: Fixed a bug where referencing parameters weren't updated when a new reference is created

***

### 0.4.6

Changes:
  * Reworked offset calculation of data mapping rules
  * Added additional options for reference point selection

Bugfixes:
  * SIM-2869: Fixed missing/wrong updating of referencing parameters when the reference changed
  * SIM-2870: Fixed crash when loading projects with referencing parameters that have a taxonomy entry as name

***

### 0.4.5

Bugfixes:
 * SIM-2834: Fixed crash when swapping the direction of geometric relations

***

### 0.4.4

New Features:
 * Resizable Network Blocks
 * Adjustable line width for connections between Network Blocks
 * Cleanup Tolerance is now a setting of the geometry model instead of a per-user setting (See View/Settings Ribbon)

Bugfixes:
 * SIM-2839: Fixed crash/error on saving for older projects where geometry relations file was not created properly.
 * SIM-2840: Fixed problem with opening the Taxonomy editor

***

### 0.4.3

Bugfixes:
 *JSON Exporter for SimComponents and SimNetworks

***

### 0.4.2

Bugfixes:
 * SIM-2836: Fixed bug where data mapping tools weren't saved

***

### 0.4.1

Bugfixes:
* SIM-2834: Fixed problem with duplicate ids in old geometry files

***

### 0.4.0

New Features:
 * Parameters with different types 
   * Primitive types double, int, string, bool
   * Enum Parameter, based on taxonomy entries. Pick a taxonomy entry as source, direct children can be used as values
 * SimMultiValueBigTables support different data types 
   * Supported types: double, int, string, bool, Null
 * GeometricSources for Parameter
   *  Parameter receive their values from geometry, similar to MultiValuePointer
 * New DataMapping 
   * Different Rule Types: Component, Parameter, Instance Face, Volume
   * Context sensitive Rules: Rules behave differently depending on their parent
     * Example: Parameter Rules in a Component Rule map the Value of the Parameter, Parameter Rules in a Instance Rule map the instance Value of the Parameter.
   * Allows direct mapping of Geometry without automatically generated components
   * Allows direct mapping of Instances
   * Replaces the old ExcelMapping
   * Mapping is performed into a SimMultiValueBigTable which can then be transferred to Excel
 * Geometric Relations
    * Define a directed relation between two BaseGeometries, can be tagged with a taxonomy entry
    * Can be created by selecting two base geometries and pressing Ctrl+P (previously parent) or by clicking the Ribbon button
    * Edit relation type in the property editor of one of the geometries
    * Added export with relations that exports all selected *.simgeo files with their relations and taxonomies
      * Select in project explorer, right click, Export with relations
      * Can be imported via the extra menu on the "Add Resource" button (Import Geometry with Relations)

Changes:
 * Removed all automatically generated Components and Parameters
 * Removed the old Excel Mapping

***

### 0.3.12

Bugfixes:
  * SIM-2753: Fixed taxonomy entry search not giving the correctly selected element cause the previous selection was not cleared properly.
  * SIM-1039: Fixed missing update of offset surfaces when geometry gets deleted.

***

### 0.3.11

Bugfixes:
* Minor bug fix with Parameters assigned to SimNetwork ports.
* SIM-2747: [Adding parameters to port components leads to crash](http://128.130.183.105:8081/browse/SIM-2747)

***
### 0.3.10

New Features:
 * Existing instances can now be added to network blocks, allowing the same object to be used in multiple networks

Bugfixes:
  * SIM-2714: Fixed a problem with the position of connectors between dynamic blocks

***

### 0.3.9

New Features:
  * Component slots now use taxonomy entries instead of a fixed set of enumeration values
  * Geometric representation for SimNetworks
  * Automatic generation of initial network geometries
  * Handling of static and dynamic Blocks in geometry (rotation, and translate) (ALT + G and ALT + R) is used to transform static blocks separately. 

***

### 0.3.8

New Features:
  * Component slots now use taxonomy entries instead of a fixed set of enumeration values
  * Geometric representation for SimNetworks
  * Automatic generation of initial network geometries
  * Handling of static and dynamic Blocks in geometry (rotation, and translate) (ALT + G and ALT + R) is used to transform static blocks separately. 

***

### 0.3.7

Bugfixes:
  * SIM-2658: Deleting a volume in the GeometryViewer now also deletes contained hole faces (as long as they aren't used in another volume
  * SIM-2660: NrTotal now only counts instances where the Geometry can be found
  * SIM-2661: Fixed missing icon for missing geometry
  * SIM-2662: Fixed "Remove Missing Geometry"

***

### 0.3.6

Bugfixes:
  * SIM-2592: Fixed aggregate (aggregate didn't do anything)
  * SIM-2603: Fixed problem with sorting not changing
  * SIM-2612: Fixed Siteplanner crashing sometimes on zoom to building
  * SIM-2613: Fixed crash when closing the GeometryViewer after the SitePlanner has been closed

***

### 0.3.5

Bugfixes:
  * SIM-2578: Fixed missing commands in PropertyEditor
  * SIM-2580: GeometryViewer no longer crashes when deleting an opening in a volume with assigned component

***

### 0.3.4

Bugfixes:
  * SIM-2574: Fixed crash when updating properties from a different thread

***

### 0.3.3

New Features:
  * DXF Importer Plugin now displays progress and validation messages
  * Added setting to the DXF Importer to scale the model on import (helps with DXF files which are drawn in different units than meters)

Changes:
  * Improved selection speed when selecting large amounts of geometry
  * Improved selection speed when selecting large number of items in the ComponentList
  * Acceleration structures during cleanup now use a maximum number of cells to prevent Out-Of-Memory issues

Bugfixes:
  * SIM-2572: Fixed component library import crashing if it contains component placeholders

***

### 0.3.2

Bugfixes:
  * SIM-2553: Fixed crash when opening geometry models

***

### 0.3.1

Bugfixes:
  * SIM-2544 CSV Import Crash
  * SIM-2545 CSV character Set German Umlaut and Power 2 / 3 not correct after import
  * SIM-2548: Fixed import of obj files where the path contains Umlaute

***

### 0.3.0

New Features:
  * Added Taxonomies

Changes:
  * Replaced reserved parameter names with default taxonomy
  * Overall performance improvements and memory usage optimization

***

### 0.2.164

New Features:
  * ValueMapping in the GeometryViewer

Changes:
  * Refactored ValueMappings such that they are separate SimObjects now
  * Performance improvements when deleing large component subtrees
  * Improved performance of cleanup and batch operations

Bugfixes:
  * SIM-2534: Fixed a memory leak in the GeometryViewer which prevented Geometry UIs from being unloaded

***

### 0.2.163

New Features:
* OnImportCoolingNetworkCommand --> StartImport happens with parallelization. (Task)

Changes:
* StartImport happens with parallelization. (Task)

Bugfixes:
* VentillationExporter had Deprecated packages.
* SIM-2498: Fixed associated components on geometry do not get removed anymore on cleanup. Split and merged geometry also retains their components.
* SIM-2509: User lists get correctly parsed in component files from vertion 6-8
* SIM-2510: Fixed wrongly displayed delete button in the Excel Tool filter list
* SIM-2519 - Changing the Color Theme of Simultan crashes
* SIM-2523: Fixed contained hole cleanup
* SIM-2522: fixed offset surface recalculation not updating values in geometry and parameters
* SIM-2520: fixed crash on resizing tables
* SIM-2517: Disabled copy/paste on of components directly on a user component list
* SIM-1844: fixed selection edgeloop not selecting edges

***

### 0.2.162

New Features:
 * New DXF Serializer
 * New Networks (Block-Port Networks)

Changes:
 * Updated plugins for the newest Version

Bugfixes:
 * SIM-2468: Deleting expanded component list yields in crash
 * SIM-2485: Fixed problem with creating new projects
 * SIM-2488: New Network Editor - Crash after deleting port
 * SIM-2489: New Network Editor - Crash after removing port in component view
 * SIM-2490: New Network Editor - Warning message when re-enabling propagation
 * SIM-2491: New Network Editor - Propagation checkbox appears to be faulty
 * SIM-2492: New Network Editor - Change subnetwork block appearance
 * SIM-2495: Crash when trying to open old network
 * SIM-2496: DXFSerializer misses instance to network assignments
 * SIM-2497: Improved import of old masterfiles

Releases Dev Versions 0.2.159-0.2.161

***

### 0.2.161 [dev]

Changes:
 * Updated plugins for the newest Version

Bugfixes:
 * SIM-2488	New Network Editor - Crash after deleting port
 * SIM-2489	New Network Editor - Crash after removing port in component view
 * SIM-2490	New Network Editor - Warning message when re-enabling propagation
 * SIM-2491	New Network Editor - Propagation checkbox appears to be faulty
 * SIM-2492	New Network Editor - Change subnetwork block appearance

***

### 0.2.160 [dev]

Bugfix: 
 * SIM-2485: Fixed problem with creating new projects

***

### 0.2.159 [dev]

New Feature:
 * New DXF Serializer
 * New Networks (Block-Port Networks)

***

### 0.2.158

Bugfixes:
  * Fixed problem with textbox content jumping by two pixels

***

### 0.2.157

Bugfixes:
 * SIM-2450: Added autogeneration for din/dout in Face components

***

### 0.2.156

Bugfixes:
 * SIM-2418: Fixed SitePlanner crashing when a building is deleted
 * SIM-2419: Fixed JumpTo for referencing components
 * SIM-2420: ReferencedBy displays the correct components (owner instead of target)

***

### 0.2.155

Bugfixes:
 * SIM-2417: Fixed problem with Siteplanner not loading references to non-toplevel components

***

### 0.2.154

Bugfixes:
  * SIM-2410: double.MaxValue and double.PositiveInfinity are handled inconsistently
  * SIM-2415: Fixed crash when importing old project with duplicate Ids
  * SIM-2416: Fixed crash when opening a SitePlanner file with missing GeoMap

***

### 0.2.153

New Features:
  * The connect operation can now be used to intersect two edges.
  * Geometry can now be copy/pasted into different layers, even in other linked models.
  * Parameter now have a setting in the property editor for their instance value propagation
    * Always propagate the value, regardless if it is enabled on the instance
    * Only propagate the value if it is enabled  on the instance
    * Never propagate the value

Changes:
  * Autogenerated propagation parameter ▼ got removed
    * Replaced by checkbox on Instances (In instance viewer)
    * Components also have a checkbox in the property editor that changes it for all instances
       * If you select multiple components with different states you can force change them all via the context menu on the checkbox

Bugfixes:
 * SIM-2085: Fixed vertices getting the same name on draw polyline and extrude operations.
 * SIM-2335: Textboxes for X/Y/Z on Vertices are working well now

 ***

### 0.2.152

Bugfixes:
  * SIM-2399: Entity3D subcomponents now get renamed when the Geometry name changes
  * SIM-2400: Fixed references from SitePlannerProjects to other resources when using SaveAs

***

### 0.2.151

New Features:
  * Rework of the Component - Geometry Synchronization
  * Components can now be assigned to Vertices and Edges
  * Multiple components can be assigned to the same Geometry

Changes:
 * New Icons for Geometry Relations

Bugfixes:
 * SIM-2396: Fixed crash on reopening after network duplication

***

### 0.2.150

New Features:
 * SIM-2333: Added help text for the mode selection button (OEM2) in the GeometryViewer

Bugfixes:
 * SIM-2327: Remove component button in GeometryViewer now has an icon
 * SIM-2332: Fixed crash when Attributes2D components point to invalid geometry types
 * SIM-2328: Fixed crash during aggregation

***

### 0.2.149

Bugfixes:
 * SIM-2276: UserComponentLists are now properly cleared when changing projects.
 * SIM-2308: Simultan does not crash anymore when you change a custom building color in the Siteplanner.
 * SIM-2315: Fixed crash when assigning components in the SitePlanner.
 * SIM-2324: Copying an Excel Tool no longer causes the mappings to be bound to the copy.

***

### 0.2.148

New Features:
 * Adjustable Transparency for GeometryViewer (see View Menu)

Changes:
 * Major rework of the project structure. Reduced number of Projects/Dlls
 * Simultan does not react to file name changes on the filesystem level anymore due to current problems in the project handling. Will be reworked once the project management will be reworked.

Bugfixes:
 * SIM-2258: Simultan no longer crashed when an external program saves a file in the working directory.
 * SIM-2259: Fixed crash when opening a SitePlanner project
 * SIM-2256: VectorCalculationEditor: Average and All Results mode buttons are no longer interchanged

***

### 0.2.147

Changes:
 * Reworked references
 * Size of Vertices can be adjusted in the GeometryViewer (see View menu)

Bugfixes
  * SIM-2249: Crash when dropping non top level components into a custom component list
  * SIM-2250: Fixed error in german translation
  * SIM-2251: Fixed crash when assigning a parameter with wrong InfoFlow to a Calculation by adding appropriate error messages
  * SIM-2252: Fixed crash when adding a component to a UserComponentList and then closing the application
  * SIM-2253: Fixed wrong item count in slot groups after adding/removing components
  * SIM-2254: Fixed missing rule assignments after renaming an ExcelTool
  * SIM-2255: Fixed crash when removing components from a custom component list

***

### 0.2.146

Bugfixes:
  * SIM-2247: Fixed missing Display Text for Rules in the Excel Mapping Window
  * SIM-2248: Crash after Login

***

### 0.2.145

Bugfixes:
 * SIM-2226: Fixed missing references after SaveAs 

***

### 0.2.144

Bugfixes:
 * SIM-2225 - Fixed crash in Save As

***

### 0.2.143

Bugfixes:
 * SIM-2223: Fixed crash when opening projects where calculations can't find parameters
 * SIM-2224: Copy calculation does not unset parameters

***

### 0.2.142

Bugfixes:
 * SIM-2221: Assets loading is now working again
 * SIM-2222: Fixed crash when deleting a parameter that is used in a ExcelUnmappingRule

***

### 0.2.141

Bugfixes:
 * SIM-2219: Fixed problem with deserializing SimInstanceType
 * SIM-2220: Fixed problem with comparing slots of references in the Excel Mapping

***

[Old Versions](Release_Log_OldVersions)

Upcoming:

New Features:
  * Added localization support to taxonomies
    * Languages can be managed per taxonomy in the property editor
    * Changing the language only changes the translation in the taxonomy editor for editing
      * Empty fields show translation of previously selected language
    * The currently selected language will be edited if changes are made
    * Rest of the UI shows the language that is selected in the Options
    * Use the square context menu on the language selection to copy or move the current translation to a different language



