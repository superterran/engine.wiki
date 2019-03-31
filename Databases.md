Engine can also manage a MySQL instance, by default it stores the mysql data dir to ./var/mysql, but you can point this anywhere, at present you are required to set a data dir. 

## Enabling the MySQL Service

in .env, set `DB_ENABLE=1` and restart engine. 

## MySQL on Host

You can choose to disable DB instance in .env and use mysql on the host os. If you symlink a socket file to ./mysql.sock, the docker composition will mount this into the container to `/mysql.sock` and you will be able to use this socket in your app. 