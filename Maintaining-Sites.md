By default, any directory within ./var/sites/ will be treated as a codebase, and files will be served out of webroot/* or webroot/pub/* for Magento 2 sites.

## 'External' sites not actually cloned in the sites/ dir
Best for this is to bind mount them to the location so docker can actually view the file, a symlink alone will not work.

$ sudo mount -o bind /home/me/repos/<codebase> <codebase>

## jwilder/proxy
### Or, playing nice with other things using port 80 (and 443?)

So let's say you have a few php projects, and you need to pivot to a site running in a docker composition. Maybe you want to have a local instance of gitlab, or maybe you're trying to build an express app. Either way, traditionally you can only bind one web server to port 80, meaning you'll have to turn off nginx to play with something else. Instead, you can add some environment variables to your docker composition, and when you up it, this container will detect the change, and proxy the connection. 

Engine leverages the jwilder/proxy container, giving you a good blend of old school and new. 