# 0.5

### 0.5.24

Bugfixes:
  * SIM-3174: Fixed crash if PDF is opened and Acrobat reader is not installed, fixed directory disappearing on move error

***

### 0.5.23

Bugfixes:
  * SIM-3169: Fixed crash when moving resources that are used by another application
  * SIM-3170: Fixed wrong editing mode for output parameters
  * SIM-3071: Fixed crash when closing SIMULTAN while a resource is used by another application

***

### 0.5.22

Bugfixes:
  * Access check is now disabled during copying in SimNetworks

***

### 0.5.21

Bugfixes:
  * SIM-3166: Fixed problem with moving folders in the ProjectExplorer

***

### 0.5.20

Bugfixes:
 * SIM-3163: Copying a SimNetwork Blocks now also copies the component assignment
 * SIM-3164: Fixed crash when adding a port to a component without having proper access rights

***

### 0.5.19

Bugfixes:
  * SIM-3162: Fix crash after importing a component library and then copy pasting
  * SIM-3161: Fix crashes on copy paste while switching users
  * SIM-3160: Fix random crashes after switching users

***

### 0.5.18

Bugfixes:
 * SIM-3155: Fixed components not assignable to multiple base geometries.
 * SIM-3154: Fixed copy&paste of geometry crashing if no active layer is selected.

***

### 0.5.17

Bugfixes:
  * SIM-3150: Fixed strange problems when starting operations while another operation is already in progress
  * SIM-3151: Fixed connect operation to merge adjacent volumes
  * SIM-3153: Fixed missing updates of taxonomy keys in the taxonomy list

***

### 0.5.16

New Features:
  * Helper method for generating a face with hole

***

### 0.5.15

Bugfixes:
  * SIM-3148: Fixed crash when parameters are contained twice in User defined component lists

***

### 0.5.14

Bugfixes:
  * SIM-3136: Fixed bug when copying vector calculations
  * SIM-3137: Fixed crash when the function parameter (karo) is empty or invalid during aggregations. For invalid functions SUM is used by default
  * SIM-3139: Fixed crash when moving components in a user-defined component list
  * SIM-3140: Fixed crash when saving SimMultiValueBigTables with 0 column or row count
  * SIM-3143: Fixed crash when deleting the last Excel tool
  * SIM-3144: Fixed crash when deleting the last row or column from a SimMultiValueBigTable

***

### 0.5.13

Bugfixes:
 * Select components button in tools caused crash

***

### 0.5.12

Changes:
 * Moved the select mapped components button in the Excel tools ribbon

***

### 0.5.11

Bugfixes:
 * SIM-3119: Fixed crash when undoing color assignments in the GeometryViewer
 * SIM-3131: Fixed missing offset surfaces when the Siteplanner has been opened first

***

### 0.5.10

Bugfixes:
 * SIM-3130: Solved issue with non-appearing property editor rows. 

***

### 0.5.9

Bugfixes:
  * SIM-3116: Fixed problem with GeoReferences interpolation in SitePlanner

***

### 0.5.8

Features:
  * GeoJSONImporter plugin and related small changes

***

### 0.5.7

Bugfixes:
  * SIM-3084: Fixed problem with UI updates when changing the visibility of empty layers

***

### 0.5.6

Improvements:
  * SIM-3070: Improved dragging of TreeView elements (clicks on background now also work)
  * SIM-3071: Improved error messages when dragging wrong parameters onto a calculation

Bugfixes:
  * SIM-3066: Fixed bug where dragging parameters to calculations wasn't possible
  * SIM-3077: Fixed problem with renaming faces to the name of the first face

***

### 0.5.5

Changes:
  * Added context menu to select parameters for input and output parameters of calculations (accessible through the square menu)
  * Recursively linked geometries are shown as Placeholder in the Geometry Manager

Bugfixes:
  * SIM-3041: Fixed linking geometries as different user crashing
  * SIM-3050: Fixed making recursive links in geometries (e.g. A->B->C->A) would crash
  * SIM-3063, SIM-3065: Reworked (again) how the language selection in the Taxonomy Editor behaves.

***

### 0.5.4

Changes:
  * Language for Taxonomies can now be selected at the top of the Taxonomy Editor
    * This will change the language for all taxonomies
    * Chooses the closest language that is available for a specific Taxonomy
  * Taxonomy Editor now shows "No Project" if no project is loaded

Improvements:
  * SIM-3033: Improved cleanup to report problems with cycle detection instead of crashing

Bugfixes:
  * SIM-2876: Selection in GeometryViewer is now properly cleared on select operations in component list and instance viewer
  * SIM-2958: Property Editor now properly selects newly created Taxonomies and Entries
  * SIM-3034: Cleanup crashes when a GeometryModel contained only vertices
  * SIM-3024: Fixed problem with missing taxonomy entries in the DataMapping when the default taxonomy gets updated
  * SIM-3047: Slots now throw an exception if an invalid taxonomy entry is added
  * SIM-3049: Fixed wrong enabled state of the "Add Parameter" button
  * SIM-3051: Fixed crash after deleting a taxonomy entry that is still in use (only happened under certain conditions)
  * SIM-3052: Fixed crash when setting a taxonomy entry key to null or empty
  * SIM-3053: Fixed missing FromParent flag when copying colors in the GeometryViewer
  * SIM-3054: Fixed memory leak in the component property editor

***

### 0.5.3

Bugfixes:
  * SIM-3038: Changing the value type taxonomy entry of a enumeration parameter does not update the selection control in the component list and property editor - fixed
  * SIM-3028: Moving items in the SlotCollection of a SimComponent also updates the UI, solving issue SIM-3028

***

### 0.5.2

Bugfixes:
  * SIM-3017: Fixed crash when saving projects after deleting a component with active DataMappings
  * SIM-3024: Fixed problem with missing taxonomy entries in the DataMapping when the default taxonomy gets updated
  * SIM-3025: Fixed problem with JSON exporter. InstanceParameters for SimEnumParameters are now use the "Key" of the InstanceParameter as a basis of export. 

***

### 0.5.1

Bugfixes:
  * SIM-3009: Fixed wrong selection display in the Network Editor after switching tabs

***

### 0.5.0

New Features:
  * Added localization support to Taxonomies
    * The user interface displays the localization selected in the Options Menu (usually the machines local)
    * Languages can be managed per Taxonomy in the Property Editor
      * Changing the language in the Property Editor only changes the translation in the Taxonomy Editor for editing
      * Empty fields show translation of previously selected language
      * The currently selected language will be edited if changes are made
      * Use the square context menu on the language selection to copy or move the current translation to a different language
  * Components now support multiple slots
    * Child components have a primary slot (which is the slot used in the ChildComponentEntry of the Parent)
  * The Network Editor now supports filtering for blocks according to the assigned Component's slot

# 0.4

### 0.4.16 (Student Release)

Bugfixes:
 * SIM-2992: Select Network should only add selection while CTRL is down
 * SIM-2993: Property Editor for networks now shows <<different>> (2) whenever different types of elements (groups) are selected
 * SIM-2995: Adding a component to a SimNetwork did not update the blocks
 * SIM-2996: Updated filter UI for adding a new Component
 * SIM-2997: Coloring a port does now also update the connectors color
 * SIM-2998: TextBoxes are now read-only whenever the network element is hidden
 * SIM-2999: Drawing Temporal connector lines now respects the global line width
 * SIM-3000: Movement operation is sometimes out of sync with the mouse
 * SIM-3001: Changed zoom wheel direction

***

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

# 0.3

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

# 0.2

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

### 0.2.140

Bugfixes:
 * SIM-2219: Fixed bug where wrong type names where used in the ExcelMapping serialization

***

### 0.2.139

Changes:
 * Refactored components and related classes

***

### 0.2.138

Changes:
 * OffsetFace Openings are now grouped by reference EdgeLoop

Bugfixes:
 * SIM-2155: Copy and paste shortcuts do not work in textboxes in the component list
 * SIM-2215: Faces missing on geometry in SitePlanner
 * SIM-2216: Live connection between GeometryViewer and SitePlanner lagging behind

***

### 0.2.137

Changes:
 * Increased a magical limit in the Excel-Mapping to temporarily solve a problem with missing mappings.

***

### 0.2.136

Bugfixes:
  * Fixed documentation not deploying properly.

***

### 0.2.135

Bugfixes:
  * SIM-2176: Fixed AccessDeniedException when propagating a referenced parameter value in a multi user setup
  * SIM-2177: Camera not stuck anymore when panning around and camera position gets too close to target.

***

### 0.2.134

New Features:
  * Camera panning around the globe
    * Pan the camera with the mouse wheel button, or the right mouse button when zoomed out

Changes:
  * When zooming out in the siteplanner, right mouse button acts as panning instead of rotation
  * Better in memory tile caching
  * Tile errors should appear less often

***

### 0.2.133

New Features:
  * Converter for converting offset faces to a regular geometry model

Bugfixes:
  * SIM-2168: Fixed crash when opening projects with empty component placeholder
  * SIM-2172: Unable to assign multiple outputs to calculation
  * SIM-2173: Geometry viewer doesn't work anymore

***

### 0.2.132

Improvements:
  * Reduced the size of the application package by several MB

Bugfixes:
  * SIM-2158: Renaming Faces in the GeometryViewer does not change Component names

***

### 0.2.131

Bugfixes:
  * SIM-2058, SIM-2156: Fixed crash of the plugin manager when plugins do not provide an icon

***

### 0.2.130

New Features:
  * Shortcuts in the Component List:
    * Delete in the ComponentList (DEL)
    * Copy Cut Paste in the ComponentList (CTRL+C, CTRL+X, CTRL+V)
    * Save project (CTRL+S)

Bugfixes:
 * SIM-2097: Submeshes now have correct initial GeorefReferences and networks are ignored.
 * SIM-2110: Fixed problem with passwords that contain an &
 * Fixed a bug where users couldn't get a role assigned

***

### 0.2.129

Bugfixes:
 * SIM-2144: New Project/Save Project As crashes with message "This file's last write access lies in the future!"

***

### 0.2.128

Bugfixes:
  * SIM-2072: Prevent creation of recursive component hierarchies causing stack overflows.
  * SIM-2132: New components can be added to sub-components in user component lists.
  * SIM-2138: Cleanup deletes parent-child relations
  * SIM-2139: Entering too many numbers in the move window causes a numeric overflow
  * SIM-2141: Deleting Component and its´ children at the same time throws NullReferenceException
  * SIM-2143: Aggregate crashes with a NullReferenceException

***

### 0.2.127

Bugfixes:
  * Fixed problem with loading plugins with certain configurations

***

### 0.2.126

Bugfixes:
  * SIM-2134: Fixed project loading error (due to duplicate Ids)

***

### 0.2.125

Bugfixes:
  * SIM-2129: All components in user component list are now loaded correctly.

***
### 0.2.124

Bugfixes:
  * SIM-2131: Fixed performance problems with opening geometry models which have conflicting structures in components

***

### 0.2.123

Bugfixes:
  * SIM-2126: Fixed a problem with geometric properties not being transferred by the Excel Mapping

***

### 0.2.122

Bugfixes:
  * SIM-2124: Fixed problem with instance state filter in excel mapping

***

### 0.2.121

New Features:
  * Added User Component Lists (UCL)
    * Can be added and opened in the Project Explorer
    * Any Component can be added to multiple UCLs
    * Components can be added to the top level of the UCL via drag and drop or the context menu
    * Top level Components in the UCL can only be detached and not directly deleted to mitigate possible unwanted deletions

Changes:
 * Refactored Instances. 

***

### 0.2.120

Info:

 * Added [[Georeferencing Documentation|GeoReferencing]]

Bugfixes:

 * SIM-2095: Made initial estimate more robust, added better error message when no suitable vertices for Georeferencing could be found, buildings that failed Georeferencing can now be deleted properly

***

### 0.2.119

Changes:
 * Enabled HTTPS certificate validation for AutoUpdate

Bugfixes:
 * SIM-2086: Fixed initial georeference coordinates not generating properly for simple meshes
 * SIM-2087: Fixed move and rotate operation not working when CTRL is pressed

***

### 0.2.118

New Features:
  * Buildings without geo references can be put into the SitePlanner
  * Buildings can now be moved and rotated in the SitePlanner
  * Building geometry can now be opened by double clicking in the SitePlanner

Bugfixes:
  * SIM-2078: Fixed crash when using a reference parameter in a calculation that doesn't have a valid target

***

### 0.2.117

Internal changes needed for SDK Releases

***

### 0.2.116:

Bugfixes:
 * SIM-2060: Added file version to SitePlanner files
 * SIM-2062: Fixed crash when the batch timer runs after removing a GeometryModel from the ModelStore

***

### 0.2.114 & 0.2.115:

Bugfixes:
 * SIM-2056: Improved Geometric Orientation calculation for excel mapping

***

### 0.2.113

Changes:
 * Reworked IPluginData for Plugins
 * Enabled InstanceViewer for all users

Bugfixes
 * SIM-2053: GeometryViewer - Exit now closes the GeometryViewer window only
 * SIM-2054: Parameter IsAutoGenerated gets saved
 * SIM-2055: Fixed crash when creating and opening a new SitePlanner resource
 * SIM-2043: Dynamic tile viewport calculation now takes actual distance to the earths geoid into account, so that it fills out the window better in most cases.

***

### 0.2.112

Bugfixes:
 * Fixed bugs and forgot to write the message before forgetting what I did :)

***

### 0.2.111

Bugfixes
 * Fixed problem with global locations in the SAVE AS functionality
 * Fixed another problem due to missing version in multivalue file
 * Fixed problem with ids when loading projects with public component files
 * Fixed bug where parameters didn't update their value when switching propagation to REF_IN
 * Fixed problem with excel tool importing (parameter unmapping rules)

***

### 0.2.110

Bugfixes:
 * SIM-2046: Fixed component export when referenced components are in the same subtree

***

### 0.2.109

Changes:
 * When importing projects with duplicate ids an error log is produced

Bugfixes:
 * SIM-2049: Corrupted projects with duplicate Ids can be opened

***

### 0.2.108

Bugfixes:
  * SIM-2038: Walls in Volume Components are duplicated

***

### 0.2.107

Bugfixes:
  * SIM-2036: Fixed crash when copying components which have references attached
  * SIM-2037: Fixed problem with unauthorized write accesses while loading Geometry files.

***

### 0.2.106

New Features:
 * Added dynamic terrain to the siteplanner
 * Exporter plugin for pressure calculation in flow-networks
 * New UI for MultiValue calculations

Reworking of:
* MultiValues
* Parameters
* Calculations
* Calculator Mappings

***

### 0.2.105

New Features:
 * GeometryViewer: Added buttons for faster creation of room lists

Improvements:
 * Slightly faster synchronization between geometry and components

***

### 0.2.104

New Features:
 * Added Icon buttons to add resources with fewer clicks

Bugfixes:
 * SIM-1949: Fixed display of Table Units
 * SIM-1954: Fixed crash when removing/readding edge and then deleting another edge
 * SIM-1958: Fixed endless loop while executing Excel mappings along references
 * SIM-1944: Fixed crash when copy and open a map
 * SIM-1958: Fixed endless loop while executing Excel mappings along references

***

### 0.2.103

Bugfixes:
 * SIM-1955: Fixed crash when deleting a network edge while syncing with the GeometryViewer
 * SIM-1951: Tables now work correctly after duplicating them
 * SIM-1948: Fixed cleanup problem with opening faces
 * SIM-1918: Fixed problem with removing missing Geo-References

***

### 0.2.102

Bugfixes:
 * SIM-1942, SIM-1941: GeoMaps can now be imported again into the siteplanner

***

### 0.2.101

New Features:
  * Added S3ElevationProvider plugin for worldwide elevation data [[Tutorial Video]](https://owncloud.tuwien.ac.at/index.php/s/nuEDDT1XwEz6qUr) [[GeoRef clarification video]](https://owncloud.tuwien.ac.at/index.php/s/F6PMT0KjBO4JRZc)
  * GeoMaps can now use elevation data provided by elevation providers (if one is installed as a plugin)
    * In Siteplanner select a GeoMap, change the provider in the Property Editor, optionally change the grid resolution
  * The height value of geo references can now be retrieved from an elevation provider
    * Click the get height button in the geo reference dialog, select provider to use
  * Import CSV File into existing MultiValue Table while preserving value pointer

Changes:
  * The delete button in the Siteplanner is now a single button for both buildings and GeoMaps

***

### 0.2.100

Changes:
  * MaxElements has to be between 0 and 20000 (obviously, 500 was still too low :))

***

### 0.2.99

Changes:
  * MaxElements has to be between 0 and 500 (obviously, 100 was too low :))

***

### 0.2.98

Bugfixes:
 * SIM-1879: Fixed not all Bauteilaufbauten are mapped to Excel
 * SIM-1930: Fixed the offset behaviour when mapping topology
 * SIM-1872: Fixed the Excel export error due to mapping out of the sheet's range

***

### 0.2.97

Changes:
 * Excel Rules can now filter for "Describes Face" and "Describes Volume" Geometric-Relations
 * Changed default values for Excel Mapping Rules (hope this now prevents crashing too often):
   * MaxElements = 10, MaxHierarchy = 3
   * By default only the subtree is traversed
 * MaxElements has to be between 0 and 100
 * MaxHierarchy has to be between 0 and 10

Bugfixes:
 * SIM-1927: Fixed another crash during aggregation
 * SIM-1894: MultiValueTable Editor: Insert above and Insert below are no longer exchanged
 * SIM-1925: Fixed crash when importing zip-file with components that have more than one geometric relation
 * SIM-1928: Fixed crash when exporting components and using a name that already exists
 * SIM-1819: Fixed another crash when importing exported components
 * SIM-1697: Fixed problem with missing references after importing a component library

***

### 0.2.96

Bugfixes:
 * SIM-1921: Creating a new ValueField (Field3D) no longer crashes
 * SIM-1922: Aggregate no longer crashes

***

### 0.2.95

Bugfixes:
 * SIM-1917: assimp.dll is now correctly deployed, fixing obj/fbx not working.

***

### 0.2.94

Bugfixes: 
 * SIM-1903: Fixed multiple imports when GeometryViewer is reopened
 * SIM-1902 & SIM-1904: Updated to newer Assimp version so it does not crash on NaN/Inf values in Texture coordinates
 * SIM-1906: Event now propagated properly so the changes on the proxy geometry persist correctly
 * SIM-1905: Assimp error message now included when an import error occurrs

***

### 0.2.93

New Features:

 * .obj and .fbx 3D-model support for network nodes [[Tutorial Video]](https://owncloud.tuwien.ac.at/index.php/s/KNyF4WAJ8S6oH1n)

Changes:

 * Network node default scale set to 1.0
 
Bugfixes:

 * SIM-1836: .mtl files for obj models are not necessary anymore

***

### 0.2.92

New Features:
 * Targets of References and Reference Placeholders can be selected via Dialog (ContextMenu > Select Component)
 * Added special selection for selecting edges where a volume is not closed

Bugfixes:
 * SIM-1890: "Remove Reference" now works on all selected references

***

### 0.2.91

New Features:

 * Parameter which are used as Ouput in Vector Calculations now copy the ValueField when copying the Component
 * ValueField pointer can be duplicate on Parameters (see ContextMenu of Parameters)

Bugfixes:

 * SIM-1875, SIM-1876: Components are disassociated when merging volumes
 * Generated subcomponents are automatically removed when a face is deleted
 * SIM-1882: Fixed "Remove missing geometric references" menu entry (enabled it)
 * SIM-1881: Electrical Grid Simulation no longer crashes when a Consumer node is not attached to a Load Profile node.
 * SIM-1854: MultiValuePointer displays the correct value now in the selection dialog for MultiValueTables
 * SIM-1853: MultiValueTable names could not be modified from the editor

***

### 0.2.90

 * Really fixed the problem with vector calculations we tried to fix in 0.2.89

***

### 0.2.89

Bugfixes:
 * SIM-1858: Excel to Parameter mappings are now stored correctly.
 * Fixed problems with vector calculations

***

### 0.2.88

Bugfixes:
 * SIM-1851: Fixed crash when deleting Table columns/rows
 * SIM-1850: Cleanup caused problems when several degenerated faces are adjacent to each other

***

### 0.2.87

Changes:
 * SIM-1839: Sub-Geometry is moved with the selected geometry when assigning a new layer
 * SIM-1846: Hole faces are not displayed as selected when selecting a Volume

Bugfixes:
 * SIM-1841: Fixed layout problems in the Layer drop-down menu
 * SIM-1843: Enabled mouse-wheel scrolling in the Layer drop-down menu
 * SIM-1835: Cleanup is (hopefully) not creating any duplicate components anymore

***

### 0.2.86

Improvement:
 * Improved error messages when a face split failed with the name of the face.
 * Improved overall performance of the GeometryViewer

Bugfixes:
 * SIM-1829: Fixed a cleanup crash caused by a wrong order of newly created EdgeLoop Vertices
 * SIM-1830: Extrude crashes no longer
 * SIM-1831: Volumes selection is again visible in the 3D view

***

### 0.2.85
Bugfixes:
 * Error messages during clean-up improved
 * 1807: The sub-components of components connected to geometry are updated properly (cut out a hole in a face and switch btw. Keep and Delete multiple times)
 * 1828: The component topology maps correctly under application of the Excel Mapping Tools
 * 1832: All fonts relevant for symbols in the UI are restored

***

### 0.2.84

Bugfixes:
 * SIM-1820: Cleanup crashes in some line-line intersection configurations
 * SIM-1823: GeometryManager search doesn't show correct layers when filtering by Geometry ID

***

### 0.2.83

Bugfixes:
 * SIM-1818: Fixed crashes when component names contain < > & "
 * SIM-1810: GeometryManager search bar now scales correctly
 * SIM-1764: Show selection only now really shows all selected geometry

Upcoming Features:
 * obj geometry file import for network nodes as ProxyGeometry

***

### 0.2.82

New Features:
 * Calculator Mappings: Calculations in components can be used by other components [\[Video Tutorial\]](https://youtu.be/bWtvbFNPgso)

Bugfixes:
 * SIM-1769: Crash when editing a duplicated Excel Tool
 * SIM-1774: Excel mapping: Table headers are not scrolling horizontally

***

### 0.2.81

Changes:
  * Reworked Geometry Manager UI.

***

### 0.2.80

Bugfixes:
 * SIM-1791: Reenabled offset surfaces

***

### 0.2.79

New Features:
  * Excel Rule Traversal can be performed with a dynamic offset (set the Traversal version of the rule to 1 in the property editor)

***

### 0.2.78

Bugfixes:
 * SIM-1786: Reenabled several cleanup operations

***

### 0.2.77

Bugfixes:
 * SIM-1773: Fixed crash when switching from a Geometry-State filter to some other filter in the Excel Mapping UI

***