# 0.5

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

[Old Versions](Release_Log_OldVersions)

Upcoming:

# Upcoming 0.6

New Features:

 * Upgrade of the whole codebase to .NET 7
 * Geometry
   * MultiGeometry (1st Part): Component Instances can now be used in several locations at the same time
   * Added special paste to the GeometryViewer to copy-paste components and instances between geometries
   * Edit instance parameters directly from the GeometryViewer
   * Add parameters with geometry source directly from the GeometryViewer
 * Networks
   * The user can now add additional Control Points for connectors in the editor. 
   * Custom positioning of Ports on Subnetworks, Blocks and in opened Subnetworks. The position of the Ports are stored in the data model.

Changes:

 * Changed zoom direction of the mouse wheel in the SimNetworkEditor
 * Re-factored the styles of the SimNetworkEditor: Now the style mostly found in the UI library. Each element has it's own stylesheet. The SimNetworkEditorWidget is now used as the basis of the editor, instead of the old SimNetworkEditor control.
 * Mouse interactions in the Network Editor are refactored (each type of interaction e.g.: PortPositioningDragOperation.cs has it's own class now)
 * BitMap cache is now used in the SimNetworkEditorWidget to increase scroll performance. (every change in the VisualizedItems should (and is) turning the cache off to handle changes in the Canvas)
 * ComponentAssignmentUtilities is added to handle the messages, and naming during the creation of ports or adding a component to a block with a component assigned. 
 * Rework of the InstanceViewer to support MultiGeometry

Bugfixes:

 * SIM-2997: Coloring a port does not update the connectors color
 * SIM-3149: ChildComponentEntry added to BlockComponent causes crash
 * SIM-3141: Drag and Drop Components on Blocks not working
 * SIM-3126: Copy Paste - Copy SimComponent reference too (for ports and blocks)
 * SIM-3112: Add Instance doesn't create (or warn) about wrong port number
 * SIM-3111: Control points of connectors aren't moved when the canvas resizes
 * SIM-3110: Block PropertyEditor: Port icon shouldn't be a button (or it should do something when clicked)
 * SIM-3107: Component name of generated port components is empty
 * SIM-3106: Assign component without ports to block with a port displays wrong message
 * SIM-3105: Connector gets deselected after moving a control point when the cursor is not over the line anymore
 * SIM-3103: Wrong positioning when adding the first block to an empty SimNetwork
 * SIM-3095: Deselection of Port positioning whenever there is ac lick in the empty background
 * SIM-3094: Selection Borders should not be rectangular
 * SIM-3093: Adding the width of the Port to the subnetwork editor
 * SIM-3092: Moving the cursor outside form the canvas does not handle port position correctly in subnetwork
