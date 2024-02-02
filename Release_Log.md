# 0.6

### 0.6.11

Bugfixes:
  * SIM-3278: Fixed crash when removing building from the SitePlanner
  * SIM-3281: Fixed bug that caused the ProxyList to freeze
  * SIM-3289: Fixed a bug where the draw buttons stayed disabled after drawing

***

### 0.6.10

New Features:
 * Added context menu to the geometry viewer property editor to show instance placements of selected geometry
 * Added methods to store per-user encrypted secrets in parameters
   * Dialog for use by plugins to store/edit per-user encrypted data
   * Added ContextMenu to String parameters in the ComponentList to show per-user encrypted data

Bugfixes:
 * SIM-3257: Fixed SitePlanner camera getting tilted when DPI scaling is used
 * SIM-3258: Fixed SitePlanner camera jumping when mouse is exiting window and DPI scaling is turned on
 * SIM-3259: Improved display of GeometricRelations in the GeometryViewer PropertyEditor when multiple geometries are selected
 * SIM-3265: Fixed wrong number of vertices when drawing a circle
 * SIM-3269: Loading indicator is now displayed on the correct screen/window
 * SIM-3279: Fixed problem with SitePlanner buildings not being shown below the mouse cursor when moving them
 * SIM-3280: Fixed an issue with mode selection when drawing a rectangle
 * SIM-3282: Fixed problem with temporary folder usage when several applications create new projects at the same time

***

### 0.6.9

Bugfixes:
  * SIM-3275: Fixed a crash in the SitePlanner DXF saving code

***

### 0.6.8 [retracted]

New Features:
  * The DataMapping now generates warnings when rules overwrites a cell that has previously been written.
  * Added methods for per-user encrypted secrets to the SimUsersManager
  * Added a loading spinner during project loading
  * Referencing an .obj, .stl, .fbx in a SimNetworks BlockComponent, displays those in the geometry of the SimNetwork
  * Users can add .obj, .stl and .fbx as proxy geometry to Vertices
  * Plugin for Importing .obj, .fbx and .stl as reference geometry

Bugfixes:
  * SIM-3209: Fixed strange behavior while performing rotation while drawing a rectangle
  * SIM-3210: Fixed missing updates of area in the GeometryViewer PropertyEditor
  * SIM-3218: Fixed application not restarting after update
  * SIM-3254: Fixed bug where references where missing when importing a component library, then saving and reloading the project
  * SIM-3268: Fixed window not maximizing correctly if hide taskbar is enabled

***

### 0.6.7

Bugfixes:
  * SIM-3255: Downgraded ClosedXML to Version 101 due to a bug with buttons in worksheets in more recent versions

***

### 0.6.6

New Features:

 * PythonIntegrationPlugin - Enables the user to attach a .py script to the Resource Explorer of the ComponentBuilder and to run it with a locally installed python version. 
 * AppSettings now have a PluginSettings Dictionary<Dictionary<string,string>> to store plugin related settings
 * InstanceParameter in Property Editor of SitePlanner

***

### 0.6.5

New Features:
  * New drawing methods for Rectangle and Circle in the GeometryViewer
  * Display of Taxonomy Name in the Component PropertyEditor (Tooltip of slots)
  * The component list now also filters for the Text and Key of Slots

Bugfixes:
  * SIM-3206: Fixed problem with deleting taxonomy entries that are still in use

***

### 0.6.4

Bugfixes:
  * Fixed wrong string key for ComponentList editor in Block and Port PropertyEditor

***

### 0.6.3

Bugfixes:
 * Fixed failing unittests on Linux systems
 * SIM-3188: Fixed wrong error message when trying to delete a plugin release from the website
 * SIM-3190: Fixed problem with loading linked resource directories
 * SIM-3195: Fixed problem with removing invalid placements/instances

***

### 0.6.2

Bugfixes:
  * SIM-3177: Fixed crash when executing an Excel Macro
  * SIM-3178: Fixed 
  * Added missing `<version>` tag to plugin projects and to the plugin template + template installer

***

### 0.6.1

In case SIMULTAN doesn't show a window after the splash screen, please delete the `%appdata%\Simultan` folder!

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

***

### 0.6.0

Retracted due to packaging problems. If you are on the 0.6.0 release, please reinstall the 0.6.1 version.

***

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

[Old Versions](Release_Log_OldVersions)

Upcoming:

