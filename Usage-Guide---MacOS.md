# Mojave

x) Install xcode, we need it for git
x) Install Docker for Mac https://docs.docker.com/v17.12/docker-for-mac/install/#download-docker-for-mac and choose the stable channel. Get docker up and running.
x) Clone engine to your path of choice, I like /Users/<user>/repos/engine, but it's arbitrary
x) run `make bin-install` to path the executable
x) create and inspect the .env file from .env.sample, the defaults should work fine
x) run `engine up` and watch the magic happen
x) set a hosts file entry, or run `make dnsmasq-install` to access the default site, site.test

