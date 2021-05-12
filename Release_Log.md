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

Upcoming: