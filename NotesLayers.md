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
* `attribute_dict`: specifies the schema as a series of name/type pairs where each pair is separated by a colon and the pairs are separated by commas.  types are specified as the Java type that will be used to represent each field - `java.lang.String` for text fields, `com.vividsolutions.jts.geom.Geometry` for geometries, `java.util.Date` for timestamps.  So for example:

    title:java.lang.String,the_geom:com.vividsolutions.jts.geom.Geometry,timestamp:java.util.Date

Most of the fields in the API request will probably be fixed for this usage - we’ll need to make some tweaks to the GeoNode setup to ensure that an appropriate target store exists (and deliberate on whether it will be shared with geonode uploads, etc.)