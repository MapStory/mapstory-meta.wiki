## Design

See [https://github.com/opengeo/mapstory/wiki/Design#wiki-notes](design wiki page) for details.

## Schema
Events layers have a fixed schema:
* `title`: String
* `description`: String
* `the_geom`: String
* `timestamp`: timestamp

All fields on event features are directly editable by the user, no saving the “last edited” time as the timestamp or other derived data.

## Layer Creation

The MapStory branch of GeoNode (https://github.com/opengeo/geonode/tree/mapstory) already has a service to allow authenticated users to create layers.  It currently expects a form POST request at `/data/create_layer` with the following fields

* `workspace`: name of the geoserver workspace to use
* `store`: name of the geoserver store to use
* `name`: name of the featuretype/layer to create
* `nativeName`: name of the backing storage unit that will be created (database table, shapefile, etc.)
* `srs`: EPSG code for the SRS to use, including EPSG: prefix
* `timeAttribute`: if provided, ensure the time dimension is set to this attribute (must match an attribute name provided in the `attribute_dict` field.
* `timePresentation`: set the time dimension presentation. One of (LIST,DISCRETE_INTERVAL,CONTINUOUS_INTERVAL). Defaults to LIST.
* `attribute_dict`: specifies the schema as a series of name/type pairs where each pair is separated by a colon and the pairs are separated by commas.  types are specified as the Java type that will be used to represent each field - `java.lang.String` for text fields, `com.vividsolutions.jts.geom.Geometry` for geometries, `java.util.Date` for timestamps.  So for example:

    >title:java.lang.String,the_geom:com.vividsolutions.jts.geom.Geometry,timestamp:java.util.Date

While the options to specify the `workspace`,`store`, and `nativeName` will still be respected if provided, the end point should use the following defaults.

* `workspace` is None (catalog will choose the default)
* `store` as defined in `settings.DB_DATASTORE_NAME`
* `name` for `nativeName`

The HTTP response for this request will either be a 401 or a 'standard' JSON response object with status 200. This object will contain a boolean `success` property and an array `errors` property. For example:

    { success : 'false', errors : ['Specified store "blah" not found'] }

Most of the fields in the API request will probably be fixed for this usage - we’ll need to make some tweaks to the GeoNode setup to ensure that an appropriate target store exists (and deliberate on whether it will be shared with geonode uploads, etc.)

The proposed name of the layer will be 'annotations_{map}' where {map} is the map id.