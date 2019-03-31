One of the goals of this project is to enable php development on ChromeOS. 

# IDE

Engine comes bundled with Visual Studio Code running as a docker container, which you can use in-browser.

## Installation

1. Install Crostini
2. Install Git

```
$ sudo apt-get install git
```
3. Install Docker
https://docs.docker.com/install/linux/docker-ce/debian/

4. Setup Engine
```
$ git clone git@github.com:superterran/engine.git ~/engine
$ cd ~/engine
$ cp .env.sample .env
$ engine up
```