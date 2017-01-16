**Data sources**

- **Junctions**: Read from a [tileset](https://github.com/mapbox/traffic-signals/blob/master/index.js#L384-L3870)
- **Reviews**: Read from a [dataset](https://github.com/mapbox/traffic-signals/blob/master/index.js#L382)
- **OSM traffic signals and stop signs**: Read from a [geojson file](https://github.com/mapbox/traffic-signals/blob/master/osmRestrictions.js)


**Steps to create a new task**

1. **Junctions**: Run the [junctions-detector](https://github.com/oini/junction-detector) tile reduce script over the required bounding box. If only junctions between certain major/minor road types are required then set these in the [script](https://github.com/oini/junction-detector/blob/master/map.js#L10-L28). Check the resulting geojson for duplicates and clip to the required shapefile. Upload the geojson(s) to studio (might require breaking the file into smaller ones if size is above 5 MB; removing line breaks also helps to reduce the file size). Create/replace the tileset and add it to the map style.

2. **Reviews**: If stats need to be refreshed, create a new dataset, put it behind a proxy (instructions on dataset-api-proxy) and replace the url [here](https://github.com/mapbox/traffic-signals/blob/master/index.js#L382).

3. **OSM traffic signals and stop signs**: Run [this overpass query](http://overpass-turbo.eu/s/lh3) over the required bbox, download as geojson and clip by a required shapefile. Save the result as [`osmRestrictions.js`](https://github.com/mapbox/traffic-signals/blob/master/osmRestrictions.js).