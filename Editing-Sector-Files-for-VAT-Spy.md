## Overview
* Use vatspy-geojson to create GeoJSON files of the VATSIM FIRBoundaries.
* Load, view and edit the polygons in QGIS
* Save for use in VAT-Spy

## Prerequisites 
> * [Download QGIS](https://qgis.org/en/site/forusers/download.html)
> * If you're not familiar with GIS applications, i can recommend this [30 minute tutorial by Karl Karlsson](https://www.youtube.com/watch?v=kCnNWyl9qSE)

> * [Download the Alpha 2 version of vatspy-geojson](https://github.com/NelisV/vatspy-geojson/releases/tag/v0.2-alpha)
> * Fork and download the wip (next month) branch of the [vatspy-data-project](https://github.com/vatsimnetwork/vatspy-data-project)
> * Download a background raster map, [Natural Earth 1:50](https://www.naturalearthdata.com/downloads/50m-raster-data/50m-cross-blend-hypso/) is a good choice. 

![](https://i.imgur.com/lEDGYdR.png)


## Set-up QGIS
Install the application and open QGIS Desktop (Non-GRASS version). 
1. First make sure the right tools are enabled: right click anywhere in the toolbar and activate the Digitizing, Advanced Digitizing and Snapping toolbars. 

![](https://i.imgur.com/lR9z8yv.png)

2. Click on the Projection Properties button in the bottom right ![](https://i.imgur.com/dt90sjs.png).
3. Select the EPSG:4326 [Projection](https://en.wikipedia.org/wiki/Map_projection).
4. Extract the Natural Earth background map and drag the .tif file in the QGIS window. A geo-referenced map is displayed. 

![](https://i.imgur.com/KhaZYQI.png)

## Parse the FIR Boundaries
To load the FIR Boundaries file in QGIS, it first needs to be converted to a supported format. In this case GeoJSON.

5. Extract the two remaining archives.
6. Open the VAT-Spy GeoJSON folder and run the executable.
7. On the first tab, load your fork's firboundaries.dat and select a save location. 

![](https://i.imgur.com/j4xMSqG.png)

8. Click the parse button
9. Drag the created .geojson file in the QGIS window. 

![](https://i.imgur.com/n3J5ODm.png)

## Convert to ESRI Shapefile
To make sure the geometry is displayed correctly on all zoom levels and simplify editing, save it as an ESRI Shapefile. 

10. Right Click on the layer. 
11. Click Export -> Save Feature As.
12. Set the Format to ESRI Shapefile.
13. Click the browse button and set a file name.

![](https://i.imgur.com/52UleaF.png)

14. Click OK: A third layer (Shapefile) is added to your workspace. This is the file you will use to do edits in. 
15. Right Click -> Remove the older layer used to create the Shapefile with to avoid confusion. 

## Displaying the Shapefile
16. Double click on the layer and navigate to the Symbology tab. 
17. Click on Simple Fill and set the Fill color's opacity to 20%. 
18. In the top right, click the Add Symbol Layer button. 
19. Set this new layers type to Outline: Marker Line with Markers on every vertex.

![](https://i.imgur.com/3TYaFZ8.png)

20. Click Apply.

![](https://i.imgur.com/TfejytM.png)

## Add Labels
21. Click the Labels tab and select Single Labels.
22. In the Value field select the ICAO property. 
23. In the Placement: Data Defined menu, set the X coordinate to CenterLon and the Y coordinate to CenterLat. This ensures it's using the label positions stored in the data. 

![](https://i.imgur.com/inv2mXP.png)

24. Click Apply.
25. Save your QGIS Project.

![](https://i.imgur.com/H0QBcJ6.png)

## Editing Sectors
25. Select the shapefile layer and turn on editing ![](http://uploads.nvoogd.nl/gallery-images/2021-05-23_0125_635).
26. Enable the Vertex Tool ![](http://uploads.nvoogd.nl/gallery-images/2021-05-23_0127_636).
27. Enable Vertex Snapping ![](http://uploads.nvoogd.nl/gallery-images/2021-05-23_0128_637).
28. By pointing, dragging and clicking, edit the polygons to your liking. New polygons can also be created using the Add Polygon Feature button ![](http://uploads.nvoogd.nl/gallery-images/2021-05-23_0130_638).

## Updating Feature Properties
29. After updating the geometry, some of it's properties still need to be updated. Right click on the layer to open its attribute table. 
30. To narrow down the list, only display edited and new features.

![](https://i.imgur.com/p0ahEwE.png)

31. Using the expression field and update selected button; update the following fields for the polygons you've made significant changes to:

| Field     | Expression                      |                                      |
|-----------|---------------------------------|--------------------------------------|
| Min_lat   | round(y_min($geometry),6)       |                                      |
| Min_lon   | round(x_min($geometry),6)       |                                      |
| Max_lat   | round(y_max($geometry),6)       |                                      |
| Max_lon   | round(x_max($geometry),6)       |                                      |
| CenterLat | round(y(centroid($geometry)),6) | A custom coordinate can also be used |
| CenterLon | round(x(centroid($geometry)),6) | A custom coordinate can also be used |

![](https://i.imgur.com/akQmAsI.png)

32. When you're done, click the save button ![](http://uploads.nvoogd.nl/gallery-images/2021-05-23_0150_639), and close the attribute table.

## Exporting as GeoJSON
33. Right click the shapefile layer.
34. Click Export -> Save Features As.
35. Save the layer as GeoJSON, make sure to use a name that indicates this file contains your edits. 

## Converting back to FIRBoundaries.dat
36. Reopen the VAT-Spy GeoJSON executable.
37. On the second tab, load the GeoJSON you just saved. 
38. Select a save location for the FIRBoundaries.dat file.

![](https://i.imgur.com/p4jkOsD.png)

39. Click Parse

## Wrap-up
Use the changed sectors from your new FIRBoundaries.dat file and replace them in the version downloaded from the github and push them. 

### Tips
* Use the snapping tool to make sure all polygons align.
* [The topology checker](https://docs.qgis.org/3.16/en/docs/user_manual/plugins/core_plugins/plugins_topology_checker.html) in the vector menu can be used to check for gaps. 
* Filter layers using [rule based layers](https://docs.qgis.org/3.16/en/docs/user_manual/working_with_vector/vector_properties.html?highlight=symbology#rule-based-renderer) in the symbology menu if you're encountering issues with layered geometry. 


