# Deployment

## For both dev and demo machines
First, **ssh to machine**
Then, **sudo su - geonode**

Template or django code changes:

    $ cd ~/geonode # or ~/mapstory
    $ git pull
    $ sudo service apache2 reload

To rebuild client:

    $ cd ~/geonode
    $ paver setup_geonode_client
    ** deploy as per next step **

For any JS deployment (client or other):

    $ cd ~/mapstory
    $ python manage.py collectstatic -c -v0

## Branches

To deploy private feature branches to dev for review, please either:

* add your remote and just branch off and merge your branch locally until a PR is ready (preferred)
* merge your branch into integration if there are conflicts

** But please don't push from dev or make any manual (non-merge) code changes there **

On the dev machine, we are using:

    opengeo/geonode:mapstory
    opengeo/mapstory:integration

On the demo(staging) machine, we are using:

    opengeo/geonode:mapstory-production
    opengeo/mapstory:production