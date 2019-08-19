[](######) Components

WebApp (ReactJS)

Server

* Nginx Web Server
* NodeJS Application Server
* NodeJS Map Server(Serves the Map that you see)
Serves Map

* Local Mongo DB Server
Stores Point Of Interest data and Airports Information data

* File Server
Stores Files



#### High Level TroubleShooting Airasia


* Log on to Kontron Server(ssh)
* Change to root user ``` sudo -s ```

* From inside the Kontron Server Log On to vcas server (ssh)
* Change to root user ``` sudo -s ```

###### Nginx

* Check if nginx is up
* ``` sudo service nginx status ```
* restart nginx if required
	```
	sudo service nginx restart

	```

* Logs for nginx can be checked at
	```
	cd /var/log/nginx

	```

* The base configuration for nginx is here

```
cd /etc/nginx/nginx.conf

```

###### MongoDB

* Check if mongoDB is up and running
* Type mongo in terminal
```
mongo

```
* If you get an error that cannot connect to Database, then

```
cd /data/db

```

```
rm mongod.lock
```

* Start the mongo Server

```
$ mongod --fork --logpath /data/log/mongod.log

```

$ export LC_ALL=C

```

* Once mongo db is started Double check mongodb is running by logging in

```
$ mongo
```

* Check if airasia database is there
* In the mongo shell

```
show dbs
```

* Check airasia db is there.
* Logs for mongo db are here
```
/data/log/mongod.log
```

###### Application and Map Server

There are two node servers running

* Application Server ( All Application Logic)
* Map Server (Serves the Maptiles to the FrontEnd)

* Check if all servers are running

```
$ pm2 list

```
* Logs for both the servers
```
$ pm2 logs
```

* Starting the servers
* Bring down all the servers first

```
pm2 stop all

```
* Flush all the logs if necessary
```
pm2 flush

```
* Start the application Server
```
$ cd airlines_airasia/airasia_server/
$ pm2 start start airasia.config.json
```

* Starting the maps server
```
$ pm2 start tile-server-gl-light — —mbtiles {path of the maps} —port {port on which we run (8081)}

```
* Once Servers are running we can view logs and system informtion using
```
pm2 monit
```


Installing tileserver gives EACCESS errors

```
npm install -g --unsafe-perm=true --allow-root tileserver-gl-light
```
