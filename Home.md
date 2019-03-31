Engine implements a multi-tennant web server so you can develop against and access all the sites at once. To accomplish this with a mix of sites across multiple platforms, it maintains multiple php-fpm instances running different versions. So a Magento 1 sites can run in the older php 5.6 while newer sites can run in php 7.1. This makes things a bit easier compared to solutions like valet.

Engine is designed to work like a bare- metal solution, but it's really a docker composition with some tooling built around it. Docker allows this to easily target multiple dev environments, not to mention making it easy to support a broad range of site types.

An important goal is to make this easy to install and maintain on multiple platforms with effectively a one liner of appimage.

## External MySQL

If you symlink a socket file to ./mysql.sock, the docker composition will mount this into the container to `/mysql.sock`
and you will be able to leverage this with your app. The composition has a db service defined for use if you do not want
to manage your own mysql instance, further defining this support will come soon.

## 'External' sites not actually cloned in the sites/ dir

Best for this is to bind mount them to the location so docker can actually view the file, a symlink alone will not work.

```
$ sudo mount -o bind /home/me/repos/<codebase> <codebase>
```
