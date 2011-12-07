## Extra Docs

These docs should be moved to a more appropriate place.

### Running MapStory in Development Mode

* Clone GeoNode, check out the mapstory branch, and build as described in the main readme.
* Clone the mapstory project, activate the GeoNode virtual env (e.g. source ../geonode/bin/activate), and then run the following:

        python manage.py syncdb
        python manage.py collectstatic -v0

* Create a `local_settings.py` with something like the following (this assumes you are running Tomcat with GeoServer & GeoNetwork):

        GEOSERVER_BASE_URL = "http://localhost:8080/geoserver/"
        GEONETWORK_BASE_URL = "http://localhost:8080/geonetwork/"
        GEONODE_CLIENT_LOCATION = "/static/static/"

* To run GeoServer and GeoNode using Jetty, go to: mapstory/geonode/src/geoserver-geonode-ext and run ./startup.sh. To use the data directory which has been synced with the dev environment (see above), a slightly modified version of the startup.sh can be used, as an example:


        #!/bin/bash
        export DISPLAY=:1
        GEONODE_HOME=/Users/bartvde/opengeo/git/mapstory/geocode
        (cd $GEONODE_HOME/src/geoserver-geonode-ext;
        MAVEN_OPTS="-Xmx512m -XX:MaxPermSize=256m - XX:CompileCommand=exclude,net/sf/saxon/event/ReceivingContentHandler.startElement" mvn jetty:run -o -Djetty.scanIntervalSeconds=0 -DGEOSERVER_DATA_DIR=/var/lib/geoserver/geonode-data/ -    DGEONODE_BASE_URL=http://localhost:8000 -Djetty.port=8080
    )

* If you are running Tomcat, make sure to change catalina.sh and add:

        CATALINA_OPTS="-Xmx512m -XX:MaxPermSize=128m -XX:CompileCommand=exclude,net/sf/saxon/event/ReceivingContentHandler.startElement"

* If you want to use a local geonode-client in debug mode then use (do not forget the extra forward slash at the end):

        GEONODE_CLIENT_LOCATION = "http://localhost:8080/"

* Add the parent directory to your Python path:

        export PYTHONPATH=../

* Run paster.

        paster serve --reload dev-paste.ini
