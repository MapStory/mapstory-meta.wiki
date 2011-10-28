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

* If you want to work off the remote services and use a local geonode-client (mapstory branch) use:

        GEOSERVER_BASE_URL = "http://mapstory.demo.opengeo.org/geoserver/"
        GEONETWORK_BASE_URL = "http://mapstory.demo.opengeo.org/geonetwork/"
        GEONODE_CLIENT_LOCATION = "http://localhost:8080/"

* Also change the following in dev-paste.ini when using the remote services:

        [app:gsproxy_app]
        use=egg:Paste#proxy
        address=http://mapstory.demo.opengeo.org/geoserver/

* Add the parent directory to your Python path:

        export PYTHONPATH=../

* Run paster.

        paster serve --reload dev-paste.ini
