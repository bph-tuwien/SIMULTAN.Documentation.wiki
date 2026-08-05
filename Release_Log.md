# 0.7

### 0.7.39

New Features:
  * Plug-in FunctionFromColor for the definition and update of a simulation according to ISO52xxx
  * Added some functions to SIMULTAN.Data.Geometry.VolumeAlgorithms
  * Added some functions to SIMULTAN.Data.Geometry.FaceAlgorithms
  * Added some functions to SIMULTAN.Data.Geometry.EdgeLoopAlgorithms
  * (Bulk) changing of a single colour channel in Faces and Volumes
  * (Bulk) assignment of components to geometry according to colour or a single colour channel

Bugfixes:
  * The GeometryViewer.DXFImporter plug-in doesn’t build Faces from less than 3 vertices

***

### 0.7.38

New Features:
  * Two taxonomies with the same key can now be merged
    * Preserves existing taxonomy entry references
  * Added GeometryViewer Shortcuts
    * `H`: Hide selected geometry
    * `Alt+H`: Unhide all hidden geometry

Changes:
  * Taxonomies can now be merged with existing ones on Component Library import

Bugfixes:
  * [SIM-4931](https://jira.it.tuwien.ac.at/browse/SIM-4931): Fixed save taking long in Siteplanner while tiles are loading
  * [SIM-4932](https://jira.it.tuwien.ac.at/browse/SIM-4932): Fixed jump to position calculated wrong when building contains linked networks
  * [SIM-4934](https://jira.it.tuwien.ac.at/browse/SIM-4934): Fixed building snapping to tiles even when manually moved
  * [SIM-4936](https://jira.it.tuwien.ac.at/browse/SIM-4936): Fixed Siteplanner operations not being cancelled when Siteplanner is closed
  * [SIM-4937](https://jira.it.tuwien.ac.at/browse/SIM-4937): Made EdgeLoops selectable so duplicate EdgeLoops can be selected and deleted
  * [SIM-4938](https://jira.it.tuwien.ac.at/browse/SIM-4938): Fixed hiding geometry not hiding normals and base edge gizmos

***

### 0.7.37

New Features:
  * Added separate color RGB inputs for the color selection dialog
    * Also added HEX color input box
  * Added button to toggle direct color display of faces/edges in the GeometryViewer
    * Shows the color set on a BaseGeometry instead of the parent color
    * Located at the bottom of the viewport

Changes:
  * More icon updates
  * Property editor now displays parameter unit on instance values for int and double parameters

Bugfixes:
  * [SIM-4926](https://jira.it.tuwien.ac.at/browse/SIM-4926): Fixed Component References not importing properly on 
  * [SIM-4927](https://jira.it.tuwien.ac.at/browse/SIM-4927): Fixed not all taxonomy entry references got correctly imported on component library import

***

### 0.7.36

Changes:
  * Upgraded to .Net 8
    * You may be prompted to install the .Net Runtime on first run
  * Updated icons
  * Added PythonHelper Library plugin to prevent conflicts if used in multiple plugins
  * Added Taxonomy Tags to Parameters 

Bugfixes:
  * [SIM-3326](https://jira.it.tuwien.ac.at/browse/SIM-3326): Added spinning mouse cursor on project save and on opening
  * [SIM-4924](https://jira.it.tuwien.ac.at/browse/SIM-4924): Fixed orthographic camera clipping on first load
  * [SIM-4925](https://jira.it.tuwien.ac.at/browse/SIM-4925): Fixed moving buildings in Siteplanner not working

***

### 0.7.35

Changes:
  * Geometry Viewer now automatically zooms to all geometry when a file is opened

Bugfixes:
  * [SIM-4907](https://jira.it.tuwien.ac.at/browse/SIM-4907): Geometry Viewer crashing if geometry with multiple placements of the same component was selected
  * [SIM-4915](https://jira.it.tuwien.ac.at/browse/SIM-4915): Geometry Viewer crashing after creating hole in volume
  * [SIM-4923](https://jira.it.tuwien.ac.at/browse/SIM-4923): Improved zoom to multiple selected geometry
  * [SIM-4920](https://jira.it.tuwien.ac.at/browse/SIM-4920): Clicking GeometryManager, or ProperyEditor button in Geometry Viewer ribbon did not select the corresponding tool window

***

### 0.7.34

New Features:
  * [SIM-4900](https://jira.it.tuwien.ac.at/browse/SIM-4900): Added expand/collapse all to Instance Viewer
  * [SIM-4901](https://jira.it.tuwien.ac.at/browse/SIM-4901): Now also showing the component name of a network element in the geometry editor property editor (if one is assigned to the network element)

Changes:
  * Updated Icons
  * Network Block/Port and Component synchronization:
    * If an instance placement is added to the block, the ports also only get a placement (not a new instance)
  * Taxonomy and Entry keys can now be edited directly in the Taxonomy list

Bugfixes:
  * [SIM-4906](https://jira.it.tuwien.ac.at/browse/SIM-4906): Unsplit operation crashing on unsupported geometry
  * [SIM-4905](https://jira.it.tuwien.ac.at/browse/SIM-4905): Initial geometry position on network convert
  * [SIM-4904](https://jira.it.tuwien.ac.at/browse/SIM-4904): Network port positioning behavior on corners
  * [SIM-4903](https://jira.it.tuwien.ac.at/browse/SIM-4903): Static indicator on blocks not updating
  * [SIM-4899](https://jira.it.tuwien.ac.at/browse/SIM-4899): Jumping from geometry to network block crashing
  * [SIM-4898](https://jira.it.tuwien.ac.at/browse/SIM-4898): GeometryViewer breaking when jumping to network block in Instance Viewer
  * [SIM-4897](https://jira.it.tuwien.ac.at/browse/SIM-4897): Inconsistent behavior when replacing block components

***

### 0.7.33

New Features:
  * Tons of updates to the Rhino Connector
  * Added Project Explorer keyboard shortcuts:
    * `Del`: Delete resource
    * `F2`: Rename resource

Changes:
  * [SIM-4896](https://jira.it.tuwien.ac.at/browse/SIM-4896): Added list of affected network names when changes happen in network ports
  * [SIM-4891](https://jira.it.tuwien.ac.at/browse/SIM-4891): Opening a network now zooms to the content
    * Opening further subnetworks saves the previous zoom scale and position and restores it upon returning

Bugfixes:
  * [SIM-4895](https://jira.it.tuwien.ac.at/browse/SIM-4895): Localized SimNetwork Editor
  * [SIM-4892](https://jira.it.tuwien.ac.at/browse/SIM-4892): Fixed port positionen in subnetworks
     * Position relates directly to the position on the block itself
     * Position is relative to canvas size, so it might change when the canvas resizes
   * [SIM-4893](https://jira.it.tuwien.ac.at/browse/SIM-4893): Fixed network editor tab title not updating properly
  * [SIM-4894](https://jira.it.tuwien.ac.at/browse/SIM-4894): Fixed manually adding port component not updating the network element

***

### 0.7.32

Bugfixes:
  * [SIM-4890](https://jira.it.tuwien.ac.at/browse/SIM-4890): Fixed SIMULTAN crashes on asset import in geometry file
***

### 0.7.31

Changes:
 * Renamed OBJImporter to MeshImporter as it supports multiple mesh types now
   * **Please Reinstall**
   * Also moved new import functionality to plugin from main UI

Bugfixes:
  * [SIM-4889](https://jira.it.tuwien.ac.at/browse/SIM-4889): Fixed OBJImporter crashing
***

### 0.7.30

New Features:
  * Added "Find Blocks" Search bar to network editor ribbon to find and zoom to blocks and subnets

Bugfixes:
  * Fixed Instance Viewer crashing when filtering network instances
  * Fixed filter in Network Editor not updating properly when entering subnetworks
  * [SIM-4885](https://jira.it.tuwien.ac.at/browse/SIM-4885): Fixed names on subnetwork blocks not updating always
***

### 0.7.29

Bugfixes:
  * SIM-4883: Fixed broken point selection and point snap caused by HelixToolkit update

***

### 0.7.28

Changes:
  * SIM-4864: When jumping to network geometry, the GeometryViewer now zooms to the selection automatically
  * SIM-4865: When zooming to a vertex, the GeometryViewer now takes ProxyGeomtries into account
  * SIM-4867: Newly created network blocks are now placed in the center of the current view
  * SIM-4868: Newly created subnetworks are now placed in the center of the current view
  * SIM-4869: Added Zoom-To-Selection functionality to the Network Editor
  * SIM-4870: Added Zoom-To-All functionality to the Network Editor
  * SIM-4875: Improved performance of range selections in the Network Editor

Bugfixes:

  * SIM-4872: The Network Editor selection rectangle no longer scales its thickness
  * SIM-4874: Fixed flickering of hover effects when selecting in the Network Editor
  * SIM-4877: Fixed wrong names for newly create network blocks and subnetwork blocks

***

### 0.7.27

Changes:
 * Updated public simultan release

***

### 0.7.26

New Features:
 * Added array parameters for doubles

***

### 0.7.25

New Features:
  * Added mesh importer to geometry viewer
    * Can import arbitrary triangle meshes of different formats using the [assimp](https://github.com/assimp/assimp) library
    * Coplanar faces and collinear edges can be merged for cleaner import
    * Supports some georeferencing depending on source file
    * Multiple containes meshed can be split into multiple geometry models and linked automatically
  * Added Siteplaner building export
    * Can export all buildings in a siteplanner file to OBJ or STL files
    * Only outer hull is supported
    * A geo-reference is used as origin of the export
      * Is used as origin for all buildings
      * Rotation to north can also be applied
  * DXF Importer Plugin converts PolyFace Mesh polygon soups in Faces (possibly with Holes)
  * DXF Importer Plugin handles nested block definitions

Changes:
 * Changed how multi-selection gets enabled, buttons and keys 1-4 are reverted back to single selection, SHIFT+1-4 add an addition mode to the selection

Bugfixes:
  * SIM-4859: Increased timeout and retries when connecting to the Rhino server
  * SIM-4860: Fixed crash when special parameter names consist only of a space character

***

### 0.7.24

New Features:
  * Vertex/Edge/Face selection can now be turned on at the same time

Bugfixes:
  * SIM-4857: Fixed crash when starting a move operation caused by the German translation

***

### 0.7.23

Bugfixes:
  * SIM-4848: Fixes windows not opening in foreground (Main window, Dialogs)
  * SIM-4849: Fixes maximized windows sometimes covering the task bar after monitor change

***

### 0.7.22

Changes:
  * SIM-4824: Improved speed of operations in the GeometryViewer by only performing triangulation when necessary

Bugfixes:
  * SIM-4826: Fixed operations sometimes not releasing the operation

***

### 0.7.21

Changes:
 * Performance improvements for Cleanup

***

### 0.7.20

New Features:
  * SimNetwork editor
    * Shortcuts
      * Copy: `Ctrl+C`
      * Cut: `Ctrl+X`
      * Paste: `Ctrl+V`
      * Select All: `Ctrl+A`
      * Move up network: `ESC`
      * Delete selected: `Del`
    * Pan editor canvas with middle mouse button (mouse wheel)
    * Box selection
    * Create control point on connection with double click
    * Added button to fix broken static connections of selected blocks
    * Open subnetwork with double click
    * Zooming now works on mouse position again

Changes:
  * Updated SimNetwork editor visuals
  * New default proxy geometry for connections
  * Renamed `SimNetworkConnector` to `SimNetworkConnection` because of frequent confusion with the geometry connectors

Bugfixes:
  * [SIM-4814](https://jira.it.tuwien.ac.at/browse/SIM-4814): Fixed regression of draw rectangle operation
  * [SIM-4805](https://jira.it.tuwien.ac.at/browse/SIM-4805): Fixed numeric errors with draw rectangle and grid snapping
  * [SIM-4806](https://jira.it.tuwien.ac.at/browse/SIM-4806): Fixed cleanup not properly handling generated vertices causing other cleanup steps to fail
  * [SIM-4799](https://jira.it.tuwien.ac.at/browse/SIM-4799), [SIM-4795](https://jira.it.tuwien.ac.at/browse/SIM-4795), [SIM-4800](https://jira.it.tuwien.ac.at/browse/SIM-4800): Manually moving vertices or rotation proxy geometries of network nodes now color broken static port edges red
  * [SIM-4787](https://jira.it.tuwien.ac.at/browse/SIM-4787): duplicating networks with geometric representations would crash
  * [SIM-4786](https://jira.it.tuwien.ac.at/browse/SIM-4786): empty subnets get proper geometry
  * [SIM-4782](https://jira.it.tuwien.ac.at/browse/SIM-4782): moving static network groups in geomtry editor now works correctly
    * Also moving single element from static group with `Alt+G` works correctly now
  * [SIM-4763](https://jira.it.tuwien.ac.at/browse/SIM-4763): removing and adding simnetworks in geometry now properly adds the model again
  * [SIM-4764](https://jira.it.tuwien.ac.at/browse/SIM-4764): Removing and adding network geometry does not crash anymore
  * [SIM-4783](https://jira.it.tuwien.ac.at/browse/SIM-4783): Hiding layers containing proxy geometries also hides the proxies now
  * Miscellaneous bugfixes for the network editor and geometry connection


***

### 0.7.19

Changes:
  * Siteplanner now shows a warning when a linked model of a model is already contained in the siteplanner.
  * Moving buildings in Siteplanner now updates linked model georeferences relative to the root model.

Bugfixes:
  * [SIM-4783](https://jira.it.tuwien.ac.at/browse/SIM-4783): Fixed hiding layers not hiding proxy geometries
  * [SIM-4784](https://jira.it.tuwien.ac.at/browse/SIM-4784): Fixed Undo/Redo of move operation in GeometryViewer using mouse position on redo.
  * [SIM-4781](https://jira.it.tuwien.ac.at/browse/SIM-4781): Fixed moving buildings with linked models crashing in Siteplanner.

***

### 0.7.18

Changes:
  * Internal changes to the merge/cleanup process

***

### 0.7.17

Changes:
  * Improved performance of Expanding/Collapsing elements in the ComponentList
  * Copy-Paste now supports copying objects of different type (Parameter, Calculation, Component) at the same time
 
Bugfixes:
 * SIM-4780: After pasting, the target component is now deselected

***

### 0.7.16

Changes:
 * Calculations now also calculate instance parameter values if the output parameter is set to PropagateNever or PropagateIfInstance with Instance Override set to True
 * The exception log now contains the SIMULTAN and SIMULTAN.ComponentBuilder version

Bugfixes:
 * SIM-4759: Fixed crash when clicking into the ValueMappingControl when no data is available

***

### 0.7.15

Changes:
 * Renamed SimInfoFlow.FromExternal to SimInfoFlow.SyncedWithExternal

Bugfix:
 * SIM-4697: Fixed crash when getting single elevation for coordinates in GeometryViewer with S3ElevationProvider.

***

### 0.7.14

New Features:
  * Added Taxonomy JSON export and import
    * Added export JSON to clipboard
  * Added update taxonomy update from file (*.txdxf, *.json) and clipboard (JSON)
  * Added taxonomy merging from file (*.txdxf, *.json) and clipboard (JSON)
    * Merges taxonomies with identical keys
    * Adds new imported entries
    * Adapts structure to imported structure
    * Updates localization
  * Added `-lastfile` launch parameter to ComponentBuilder to automatically open the last opened file on startup
  * Added "Reset Camera" button to Siteplanner to reset the camera back to the surface if something goes wrong
  * Added "Clear Tile Caches" button to Siteplanner to clear all the tile caches (including elevation providers

Bugfixes:
  * SIM-4719: Fixed Siteplanner loading to small region of tiles and or wrong zoom level
  * SIM-4729: Fixed deletion of proxy geometries when the vertex gets deleted
  * SIM-4736: Fixed search in the ComponentInstanceSelectionDialog

***

### 0.7.13

New Features:
  * EdgeLoops now have a oriented BaseEdge that can be used to describe a consistent orientation

***

### 0.7.12

New Features:
  * Added perpendicular snapping
  * Added fixed distance drawing mode
  * Update building elevation to highest accuracy elevation from elevation provider after moving it in the Siteplanner

Changes:
  * Moved some Siteplanner project handling from data model to UI code

Bugfixes:
  * Siteplanner move operation not working properly if moved around the globe
  * Siteplanner move and rotate operation not preserving elevation differences between geo references

***

### 0.7.11

Bugfixes:
  * SIM-4711: Fixed missing line display in Function Field Editor
  * SIM-4712: Fixed problem with drawing lines in the Function Field Editor
  * SIM-4713: Fixed crash when clicking on the help button

***

### 0.7.10

Bugfixes:
 * SIM-4697: Fixed crash when getting single elevation for coordinates in GeometryViewer with S3ElevationProvider.
 * SIM-4706: Fixed old network editor property editor not showing parameter names

***


### 0.7.9

New Features:
  * GeometryViewer:
    * Configurable grid
    * Snapping to grid plane and snapping to grid points
      * Grid orients to front/top/side view
      * Offset to plane will be kept on operations when in front/top/side view
        * Can be temporarily disabled with holding the shift key
      * Toggle buttonfor grid point snapping is in bottom bar
    * Custom grid location/orientation on any face
      * Select face then press middle mouse button (click mouse wheel)
        * There is also a button in the bottom bar for that
      * Grid origin is set to first vertex of the face's base edge and first axis is also set to the base edge's direction
      * Click middle mouse again to swap origin to second vertex
      * Deselect face and click middle mouse again to reset the grid
    * Orhtogonal snapping to coordinate axis directions
    * Orthographic camera mode (Shortcut: 'O', Button in bottom bar next to snapping toggles)
    * Added MSAA (Antialiasing) setting for better visuals (smoother edges)
    * Rectangle and circle drawing snap to grid plane if drawing is started on the grid
    * Added "edge skipping" in draw polyline operation
      * When holding shift while drawing a vertex no edge will be created and you can continue drawing

Changes:
  * SimMultiValueBigTable now supports uint, long, ulong in addition to the existing int, double, string, null values

Bugfixes:
  * SIM-4657: Fixed rectangle and circle drawing snapping not working properly and sometimes causing errors
  * SIM-4694: Fixed Ids being displayed as negative values in the UI
  * SIM-4695: Fixed DataMapping preview

***

### 0.7.8

Bugfixes:
  * SIM-4693: Fixed missing Geometry Ids in the DataMapping results

***

### 0.7.7

Bugfixes:
  * SIM-4688: Fixed problem with mapping large numbers into Excel
  * SIM-4690: Setting the main slot now works on all selected Components
  * SIM-4692: Fixed a crash when deleting DataMappingRules

***

### 0.7.6

Bugfixes:
  * SIM-4686: Fixed crash when Saving after importing an ExcelMappingTool with mapped components

***

### 0.7.5

Bugfixes:
  * SIM-4681: Fixed crash in the CSV Importer when the File is opened by another Application
  * SIM-4683: Fixed wrong selection mode in the TaxonomyEditor

***

### 0.7.4

Changes:
  * Reduced lags in the SitePlanner
  * Reduced memory consumption of tiles in SitePlanner
  * Optimized tile loading

Bugfixes:
  * SIM-4664: Fixed tiles not loading properly in camera region

***

### 0.7.1

New Features:
  * New (and improved) Plugin system. Plugins now support dependencies between plugins.

***

# 0.6

### 0.6.35

Bugfixes:
  * SIM-4660: Fixed SitePlanner showing wrong tiles on some machines (corrupted tile cache)

***

### 0.6.34

Bugfixes:
  * SIM-4660: Fixed Siteplanner memory leaks and race condition on tile update

***

### 0.6.33

Bugfixes:
  * SIM-4638: Fixed missing name updates for DataMapping Rules and Tool in the Component Context Menu
  * SIM-4653: Fixed issue with exporting single child components from the ComponentList

***

### 0.6.32

Bugfixes:
  * SIM-4635: Fixed volumes with geometry attached to holes may had wrong orientation (and therefore volume) in edge cases.

***

### 0.6.31

Changes:
 * Added dark theme for DatePicker and added DateTimePicker control

***


### 0.6.30

Bugfixes:
 * SIM-4602: Fixed linked files not updating once a linked file search path was added
 * SIM-4625: Fixed network block property editor not updating on component assign/remove

***

### 0.6.29

Bugfixes:
 * SIM-4624: Fixed Instance Property editor broken for enum Parameters
 * Fixed some crashes when working with SimNetwork component assignments

***

### 0.6.28

New Features:
  * Added face normals display to GeometryViewer when selecting faces

Bugfixes:
  * SIM-4593: Fixed override checkbox on instance parameters in GeometryViewer not working on multi select

***

### 0.6.27

New Features:
  * SIM-4604: Added XMI Exporter for Networks (similar to JSON export)

***

### 0.6.26

Changes:
 * The update branch is now saved per installation instead of globally
 * Triangulation for rendering now works better with adjacent holes, but may still wrong in edge cases.

Bugfixes:
  * SIM-4595: Removed hole merging again as it was causing issues. (Adjacent holes will not be merged on cleanup)

***

### 0.6.25

Bugfixes:
  * SIM-2463: Fixed having adjacent Holes in a Volume would crash.
  * SIM-4587: Fixed Layer deleting taking long when geometry was selected.
  * SIM-4588: Fixed Layers having same Ids as Geometry sometimes on old models. Those Layers get a new Id on file open.
  * SIM-4589: Fixed Problem with Holes/Volumes during Cleanup and Connect
  * SIM-4590: Fixed ArgumentNullException on GeometryModel open.

***

### 0.6.24

Bugfixes:
  * SIM-3395: Fixed initial georeferencing of builings caused errors sometimes

***

### 0.6.23

Bugfixes:
  * SIM-3381: Fixed problem with drawing operation UI staying blocked when aborting a draw operation
  * SIM-3387: Fixed crash when trying to export geometry with an Exporter Plugin

***

### 0.6.22

Improvements:
 * The UI no longer forces users to have unique slot extensions
 * The TaxonomyList now supports "DEL" as a shortcut and has a delete button in the ribbon

Bugfixes:
 * SIM-3372: Fixed crash when trying to resize FunctionField axis
 * SIM-3380: Fixed a problem with migrating faces with holes when the EdgeLoops were duplicated
 * SIM-3382: Holes are now added automatically to the volume when the parent face was part of a volume

***

### 0.6.21

Improvements:
 * Performance optimization for the SitePlanner to handle large numbers of buildings better while opening it

Bugfixes:
  * SIM-3362: Fixed wrong text in the "Do you want to Save?" messagebox

***

### 0.6.20

Bugfixes:
  * SIM-3360: Fixed crash when copying volumes with holes (missing hole loops in Offset Geometry)

***

### 0.6.19

New Features:
  * All faces now have a Base Edge used to define a consistent base orientation

Changes:
  * Volumes now support holes through the volume
  * Volumes now include hole faces
    * Volumes with empty holes are no longer considered closed

Bugfixes:
  * Fixed problems with linked resource files not working correctly
  * SIM-3356: Fixed problem with exporting Placements in the JSON Export
  * SIM-3357: Generated a new Schema that matches the current JSON Export
  * SIM-3358: Fixed problem with exporting Parameter type specific properties (like Min-Value and Max-Value) in the JSON Exporter
  * SIM-3359: Fixed wrong tolerance in FaceAlgorithms.FaceToXZMapping

***

### 0.6.18

New Features:
  * Added option to enable/disable instance propagation from the PropertyEditor of the GeometryViewer and SimNetworkEditor

***

### 0.6.17

New Features:
  * The ComponentBuilder now asks if the user wants to save before closing

Bugfixes:
  * SIM-3348: Component Name changes are not reflected in the SimNetwork Editor
  * SIM-3350: Positioning of Subnetwork ports is now correct when opening the subnetwork from a parent Network
  * SIM-3351: Adding/Removing Parameters is now reflected in the SimNetwork PropertyEditor
  * SIM-3353: Subnetwork Blocks no longer "jump" when being selected

***

### 0.6.16

New Features:
  * Added a infinite zoom toggle in the View/Settings tab of the GeometryViewer to enable/disable the feature
    * Deactivating useful when closely inspecting geometry

Changes:
  * Zoom in Siteplanner now does not zoom infinitely anymore to prevent the target from moving when close up to buildings
    * The infinite zoom can be temporarily activated again by holding `Left Shift` on the keyboard

Bugfixes:
  * SIM-3335: Fixed camera target moving about when closely inspecting buildings in Siteplanner

***

### 0.6.15

Changes:
  * Plugins now use the FileVersion instead of the ProductVersion

***

### 0.6.14

Bugfixes:
  * SIM-3336: Fixed problem with hole faces disappearing when keeping unreferenced geometry
  * SIM-3337: Fixed crash when deleting parameters that were previously used in a calculation

***

### 0.6.13

Bugfixes:
  * SIM-3338: Fixed problem with EnumParameters when using SaveAs
  * SIM-3339: Fixed problem with zero sized network blocks. Blocks are now limited to a minimum size of 40

***

### 0.6.12

New Features:
  * Added algorithm to flatten a GeoReferenced area, giving a common, orthogonal coordinate system for multiple buildings
  * Allow the user to jump to a related SimNetworkElement from the GeometryViewer
  * Allow the user to jump to related Geometry from the SimNetworkEditor

Bugfixes:
  * SIM-3295: Fixed linked resource files reverting to absolute path when their lookup dir gets removed or is not found

***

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


[Old Versions](Release_Log_OldVersions)

Upcoming:

 * SIM-4777: Fixed Terms dialog not showing up after cancelling it
 * SIM-4804: Fixed wrong translation when performing a relative 2D movement in the GeometryViewer
 * SIM-4747, SIM-4748: The application is now asking the user if they want to save before closing a project in any way