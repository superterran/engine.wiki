Engine is designed to work like a bare- metal solution, but it's really a docker composition with some tooling built around it. Docker allows this to easily target multiple dev environments, not to mention making it easy to support a broad range of site types.

An important goal is to make this easy to install and maintain on multiple platforms with effectively a one liner of appimage.


## 'External' sites not actually cloned in the sites/ dir

Best for this is to bind mount them to the location so docker can actually view the file, a symlink alone will not work.

```
$ sudo mount -o bind /home/me/repos/<codebase> <codebase>
```
