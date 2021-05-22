### Overview
* Use vatspy-geojson to create GeoJSON files of the VATSIM FIRBoundaries.
* Load, view and edit the polygons in QGIS
* Save for use in VAT-Spy

### Prerequisites 
> * [Download QGIS](https://qgis.org/en/site/forusers/download.html)
> * If you're not familiar with GIS applications, i can recommend this [30 minute tutorial by Karl Karlsson](https://www.youtube.com/watch?v=kCnNWyl9qSE)

> * [Download the latest version of vatspy-geojson](https://github.com/NelisV/vatspy-geojson/releases)
> * Fork and download the wip (next month) branch of the [vatspy-data-project](https://github.com/vatsimnetwork/vatspy-data-project)
> * Download a background raster map, [Natural Earth 1:50](https://www.naturalearthdata.com/downloads/50m-raster-data/50m-cross-blend-hypso/) is a good choice. 

![](https://i.imgur.com/lEDGYdR.png)


### Set-up QGIS
Install the application and open QGIS Desktop (Non-GRASS version). 
1. First make sure the right tools are enabled: right click anywhere in the toolbar and activate the Digitizing, Advanced Digitizing and Snapping toolbars. 

![](https://i.imgur.com/lR9z8yv.png)

2. Click on the Projection Properties button in the bottom right ![](https://i.imgur.com/dt90sjs.png).
3. Select the EPSG:4326 [Projection](https://en.wikipedia.org/wiki/Map_projection).
4. Extract the Natural Earth background map and drag the .tif file in the QGIS window. A geo-referenced map is displayed. 

![](https://i.imgur.com/KhaZYQI.png)

### Parse the FIR Boundaries
To load the FIR Boundaries file in QGIS, it first needs to be converted to a supported format. In this case GeoJSON.

5. Extract the two remaining archives.
6. Open the VAT-Spy GeoJSON folder and run the executable.
7. On the first tab, load your fork's firboundaries.dat and select a save location. 

![](https://i.imgur.com/j4xMSqG.png)

8. Click the parse button
9. Drag the created .geojson file in the QGIS window. 

![](https://i.imgur.com/n3J5ODm.png)

### Convert to ESRI Shapefile
To make sure the geometry is displayed correctly on all zoom levels and simplify editing, save it as an ESRI Shapefile. 

10. Right Click on the layer. 
11. Click Export -> Save Feature As.
12. Set the Format to ESRI Shapefile.
13. Click the browse button and set a file name.

![](https://i.imgur.com/52UleaF.png)

14. Click OK: A third layer (Shapefile) is added to your workspace. This is the file we will use to do our edits in. 
15. Right Click -> Remove the older layer we used to create the Shapefile with to avoid confusion. 

### Displaying the Shapefile
16. Double click on the layer and navigate to the Symbology tab. 
17. Click on Simple Fill and set the Fill color's opacity to 20%. 
18. In the top right, click the Add Symbol Layer button. 
19. Set this new layers type to Outline: Marker Line with Markers on every vertex.

![](https://i.imgur.com/3TYaFZ8.png)

20. Click Apply.

![](https://i.imgur.com/TfejytM.png)

### Add Labels
21. Click the Labels tab and select Single Labels.
22. In the Value field select the ICAO property. 
23. In the Placement: Data Defined menu, set the X coordinate to CenterLon and the Y coordinate to CenterLat. This ensures we're using the label positions stored in the data. 

![](https://i.imgur.com/inv2mXP.png)

24. Click Apply.

![](https://i.imgur.com/H0QBcJ6.png)

### Editing Sectors


