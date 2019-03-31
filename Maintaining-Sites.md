By default, any directory within ./var/sites/ will be treated as a codebase, and files will be served out of webroot/* or webroot/pub/* for Magento 2 sites.

## 'External' sites not actually cloned in the sites/ dir
Best for this is to bind mount them to the location so docker can actually view the file, a symlink alone will not work.

$ sudo mount -o bind /home/me/repos/<codebase> <codebase>