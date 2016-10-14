Welcome to the power_tracer wiki!

# Integrating spatial visualization with our javascript apps
We can use tiles from [OpenStreetMap](https://www.openstreetmap.org) and hence make our maps application online or completely offline

The options for maps interaction api can be **_Leaflet, OpenLayers, Google Maps_** (Google maps does not make it legal to download tiles for offline use so do not try to use it)

Preferred tiles can be [OpenStreetMap tiles](https://wiki.openstreetmap.org/wiki/Tiles)

Preferred JavaScript library can be [Leaflet](http://leafletjs.com/) because of its modular nature, easy api and lesser memory footprint, availability of several plugins, the code base is newer, and takes advantage of recent features of JavaScript, plus HTML5 and CSS3

However when compared to OpenLayers, Leaflet lacks features OpenLayers supports, such as Web Feature Service (WFS) and native support for projections other than Google Web Mercator (EPSG 3857).

## Basics
1. Maps generally use [Tiles](https://wiki.openstreetmap.org/wiki/Tiles) for showing the map images
2. Tiles are rectangular fixed size images that are loaded at different zoom levels so as to get the feel of a single image being loaded and to overcome the resolution problem and map label display problems.
3. Vector based maps are also used but it is not used extensively now and their usage is also declining
4. The tiles are named and thus loaded by the [Slippy map tilenames](https://wiki.openstreetmap.org/wiki/Slippy_map_tilenames) naming convention (to calculate tilenames for a coordinate)

## Important points about the Leaflet Library
1. A container is a HTML element that holds the map in it
2. A [layer](http://leafletjs.com/reference.html#ilayer) represents any object attached to a particular location (or set of locations) on a map.
(such as tile layers, markers, popups, image overlays, vector layers and layer groups.)
3. A [LayerGroup](http://leafletjs.com/reference.html#layergroup) is used to group several layers and treat them as one layer
4. A function [latLngToContainerPoint](http://leafletjs.com/reference.html#map-latlngtocontainerpoint) can be used to get the container pixel location for a given Latitude/Longitude location of the Leaflet map
5. [getZoom](http://leafletjs.com/reference.html#map-getzoom) can be used to get the current zoom of the map

### About Coordinate Reference Systems (CRS) and projections
1. Coordinate Reference System, CRS is for projecting lat/lng points into pixel coordinates and back.By default the Coordinate Reference System ([CRS](http://leafletjs.com/reference.html#icrs)) for Leaflet is [EPSG3857](http://leafletjs.com/reference.html#defined-crs-l.crs.epsg3857) that is used by most of the online maps (including OpenStreetMap Tiles). EPSG3857 is Spherical Mercator projection / Web Mercator Projection
2. If we want to visualize flat images by Leaflet (like [here](http://kempe.net/blog/2014/06/14/leaflet-pan-zoom-image.html)), then we can use the [L.CRS.Simple](http://leafletjs.com/reference.html#defined-crs-l.crs.simple) Coordinate Reference System
3. A projection provides methods to project lat/lng coordinates into a 2D point on the map. A projection is used by the CRS. The EPSG3857 uses the [Spherical Mercator Projection](http://leafletjs.com/reference.html#projections-l.projection.sphericalmercator) that is already present in the Leaflet library
4. The function [latLngToContainerPoint](http://leafletjs.com/reference.html#map-latlngtocontainerpoint) actually uses the [project](http://leafletjs.com/reference.html#iprojection-project) and [unproject](http://leafletjs.com/reference.html#iprojection-unproject) methods in its [calculation](http://gis.stackexchange.com/questions/69124/leaflet-container-coordinates-vs-layer-coordinates) which in turns makes use of the [Spherical Mercator Projection](http://leafletjs.com/reference.html#projections-l.projection.sphericalmercator) provided by the Leaflet library

## Custom Visualisation of Map data by Leaflet Plugins
1. To create a custom visualizing function based on the geo-spacial data like Leaflet [HeatLayer](https://github.com/Leaflet/Leaflet.heat/blob/gh-pages/src/HeatLayer.js) Plugin, a Leaflet plugin [Leaflet Canvas Overlay](http://bl.ocks.org/sumbera/11114288) which is based on the Leaflet HeatLayer Plugin can be used
2. The custom drawing on the map canvas can be done by the function **drawingOnCanvas** that is exposed the Leaflet Canvas Overlay plugin. Inside  the function while drawing on the canvas, we provided with the variables _canvas, bounds, size, zoomScale, zoom, options_
3. The example and source of this plugin can be found at [http://bl.ocks.org/sumbera/11114288](http://bl.ocks.org/sumbera/11114288)
4. While drawing the data visualization on the canvas during the redraw or drawingOnCanvas method, if we consider the _zoom_ variable (precisely speaking **Math.pow(2,params.zoom)**), we can create a heatmap like visualization that will be varying according to the zoom
5. Leaflet has a plugin [PointInLayer](https://github.com/mapbox/leaflet-pip) that uses [ray casting algorithm](https://github.com/substack/point-in-polygon/blob/master/index.js) to determine if a point is inside a geoJSON or not, but the processing overhead would be very high for this, since we have to evaluate for all points inside the layer polygon. So we can consider the geoJSON bounding box for visualization.

## Miscellaneous
1. Refer [this](http://mikefowler.me/2014/06/10/drawing-geojson-in-a-canvas/) article which uses Mercator projection on a Mercator world map image and draws on it. This can be an excellent light weight solution to create a map from scratch
2. We can use [Proj4.js](https://github.com/proj4js/proj4js) for [converting](http://stackoverflow.com/questions/22484363/drop-marker-with-3857-projection-in-leafletjs) between projection systems (or CRSs) 

## Todos
1. Map stretching
2. Draw inside the geoJSON boundaries only instead of bounding box