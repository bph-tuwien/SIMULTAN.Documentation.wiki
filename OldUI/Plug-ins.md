## Rhino Exporter

This plug-in provides an export command to convert geometry from Rhinoceros 6 to the Simultan geometry format and save it as a SimGeo file.

### Installation

This plug-in requires an activated version of Rhinoceros 6.

Installation is handled via the Rhinoceros plug-in manager which can be reached via the command _PlugInManager_ or _Tools_ -> _Options_ -> _Plug-ins_. In the plug-in manager click on the button _Install_ and select the file _RhinoExporter.rhp_. Eventually, the exporter should be visible in the plug-in list with the name _RhinoExporter_.

### Usage

This plug-in currently provides a single command which can be started via the command line.

**Command:** _ExportSimultan_

**Options:**
* _Collapse (default: yes)_: controls whether collinear points on a polyline should be collapsed.

**Needed Input:**
* A file dialog is opened to select a target location to save the SimGeo file to.

**Effect:**
Converts all existing _meshes_ from the currently openend file to the SIMULTAN geometry format, auto-detects volumes and exports it as a SimGeo file. **Note: Only objects of type mesh (open/closed) are exported!**

### Errors

If certain meshes cannot be exported or the final cleanup fails, an error message is written to a log file in the format "Log\_ExportSimultan\_dd-MM-yyy\_HH-mm.txt" and export is cancelled.

In addition, the plug-in tries to automatically detect enclosed volumes in the exported model. This might fail but doesn't cause the export to stop. Instead, no volumes are exported.