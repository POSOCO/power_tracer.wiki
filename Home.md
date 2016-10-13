Welcome to the power_tracer wiki!

# Integrating GIS with our javascript apps
We can use tiles from OpenStreetMap and hence make our maps application online or completely offline

The options for maps interaction api can be **_Leaflet, OpenLayers, Google Maps_** (Google maps does not make it legal to download tiles for offline use so do not try to use it)

Preferred tiles can be OpenStreetMap tiles

Preferred JavaScript library can be Leaflet because of its modular nature, easy api and lesser memory footprint, the code base is newer, and takes advantage of recent features of JavaScript, plus HTML5 and CSS3

However when compared to OpenLayers, Leaflet lacks features OpenLayers supports, such as Web Feature Service (WFS) and native support for projections other than Google Web Mercator (EPSG 3857).

To convert latLng to pixel refer [http://stackoverflow.com/questions/22484363/drop-marker-with-3857-projection-in-leafletjs](http://stackoverflow.com/questions/22484363/drop-marker-with-3857-projection-in-leafletjs) or [http://gis.stackexchange.com/questions/153849/how-to-access-leaflet-epsg3857-coordinates](http://gis.stackexchange.com/questions/153849/how-to-access-leaflet-epsg3857-coordinates) or [L.Map.latLngToLayerPoint](http://gis.stackexchange.com/questions/153849/how-to-access-leaflet-epsg3857-coordinates) or [this](http://gis.stackexchange.com/questions/69124/leaflet-container-coordinates-vs-layer-coordinates)

The pixel coordinates in Leaflet are referred to as Point. So we have to use the methods **project** and **unproject** in our apps to convert LatLng to Pixels and viceversa
[http://stackoverflow.com/questions/22032270/how-to-retrieve-layerpoint-x-y-from-latitude-and-longitude-coordinates-using](http://stackoverflow.com/questions/22032270/how-to-retrieve-layerpoint-x-y-from-latitude-and-longitude-coordinates-using)