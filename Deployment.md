# Deployment

## Simple Updates
**Just mapstory, no "core" changes**

    $ ssh mapstory.demo.opengeo.org
    $ cd /var/www/mapstory/wsgi/mapstory
    $ sudo git pull
    $ sudo rm -rf static/
    $ sudo /var/lib/geonode/bin/python manage.py collectstatic -v0

## Full Updates
**GeoNode + GeoServer + MapStory custom theme and templates**

1. Rebuild GeoNode .tar.gz archive from opengeo's mapstory branch

>       (geonode) $ paver name=GeoNode_MapStory_2 make_release
>       (geonode) $ ls shared/GeoNode_MapStory_2.tar.gz

2. Use geonode-deb to build a debian package for GeoNode.  For mapstory custom builds we are using the +mapstoryN suffix (each N should be an incremented number, we started at 1.  You can see the current installed version on the demo server with `dpkg-query -l geonode`.

3. Upload geonode*.deb to server and install with `sudo dpkg -i geonode-1.1+RC2-mapstoryN.deb` dpkg will probably prompt you to review changes for the config files where they differ (most of them do.)  We are probably going to want to just stick with our configurations for the most part.  If you're not sure though, please ask dwins or jjohnson about it.

> **Note** We have had some issues with the installer overwriting the geoserver configuration in `/etc/geonode/geoserver/web.xml` with an outdated and incompatible version of the file.  There's a copy of the updated version in `~dwinslow/web.xml`

4. Re-run the collectstatic script as described in the "Simple Updates" section above.