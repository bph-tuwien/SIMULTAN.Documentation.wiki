# Automatic GeoReferencing

If you do not know the exact geospatial coordinates of a building automatic GeoReferencing can be used. To do so, make sure the building does not have any GeoReferences. Then simply drag the building into the Siteplanner. The Siteplanner will try to find suitable vertices and determine initial geospatial corrdinates in the currently viewed area. After that the building can be placed on the map directly using the mouse.

Suitable vertices are found by looking for the vertex that is nearest to the y=0 plane and then finding vertices on this points y plane with a 10cm tolerance. Then 3 vertices that are far apart from each other in the x and y direction are determined. If your building has a basement/cellar, make sure that this part of the building is below the y=0 plane in the GeometryViewer.

If no suitable vertices can be found, automatic GeoReferencing can not be done. Then you either need to add suitable vertices, if applicable, or perform the GeoReferencing manually.

# Manual GeoReferencing

Manual GeoReferencing can be done in the GeometryViewer. To correctly GeoReference a building use vertices that reside on the same y plane, are far apart from each other and are not colinear (they sould span a triangle). You need to add GeoReferences to at least 3 vertices.

To set the GeoReference of a vertex, select it and click on the corresponding button in the ribbon toolbar. Then input the geospatial coordinate for the vertex.

