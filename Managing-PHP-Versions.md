By default, engine comes with several php-fpm images to use and will generally direct you to the latest version (which is 7.2 at the time of this doc), but it has some tools that allow you to peg different codebases different version.

The easiest way is by modifying the .env file and restarting engine. The .env file contains the following...

```
PHP56_ENABLE=1
PHP70_ENABLE=1
PHP71_ENABLE=1
PHP72_ENABLE=1
```
These let you add/remove the composition pieces that bring in the php versions. Setting one of these to `0` disables that version of PHP entirely, for every site.

```
TYPE_M1=php56
TYPE_M2=php70
```
Engine uses types to determine what nginx config to use with which site, you can set a default php version per site, this way Magento 1 (for example) will use php 5.6 while Magento 2 will default to 7.0. 

```
PHP_DG=php70
PHP_RB=php71
```
For when the php version for your site type isn't good enough, you can follow the `PHP_<CODE>` convention to peg specific sites to a php version.
