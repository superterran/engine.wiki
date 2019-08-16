# Mojave


1. Install xcode, we need it for git
2. Install Docker for Mac https://docs.docker.com/v17.12/docker-for-mac/install/#download-docker-for-mac and choose the stable channel. Get docker up and running.
3. Clone engine to your path of choice, I like /Users/<user>/repos/engine, but it's arbitrary
4. run `make bin-install` to path the executable
5. create and inspect the .env file from .env.sample, the defaults should work fine
6. run `engine up` and watch the magic happen
7. (experimental) set a hosts file entry, or run `make dnsmasq-install` to access the default site, site.test
7. configure your host file, for example `127.0.0.1    site.test m2.site.test`

Give it a whirl in a browser!
