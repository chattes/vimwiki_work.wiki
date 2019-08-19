#### Mongo DB Setup

* Installing MongoDB

(Installing MongoDB)[https://www.liquidweb.com/kb/how-to-install-mongodb-on-ubuntu-14-04/]

* Reading Logs

```
tail -f mongod.log
```

* Keeping Log Files Small

(Small Log files)[https://dba.stackexchange.com/questions/25658/how-to-keep-mongodb-log-small-via-the-conf-file-or-other-persistent-method]

[https://stackoverflow.com/questions/9884233/mongodb-service-is-not-starting-up](https://stackoverflow.com/questions/9884233/mongodb-service-is-not-starting-up)
[https://stackoverflow.com/questions/46617153/mongod-service-file-should-be-placed-in-etc-systemd-or-lib-systemd-in-ubuntu](https://stackoverflow.com/questions/46617153/mongod-service-file-should-be-placed-in-etc-systemd-or-lib-systemd-in-ubuntu)





#### NodeJS setup using nvm

* Installing

(Installing with nvm)[https://www.liquidweb.com/kb/how-to-install-nvm-node-version-manager-for-node-js-on-ubuntu-14-04-lts/]


* Installing tileserver-gl-light as Root user gives error

```
sudo npm install -g module --unsafe-perm
```

* Log Rotate Server Logs using PM2

(Logrotate PM2)[https://github.com/keymetrics/pm2-logrotate](https://github.com/keymetrics/pm2-logrotate)

* PM2 server start script

(Startup Script PM2) [http://pm2.keymetrics.io/docs/usage/startup/](http://pm2.keymetrics.io/docs/usage/startup/)


#### MapServer Setup


Errror when starting tileserver-gl-light with pm2

```
vagrant@vagrant:~$ pm2 start tileserver-gl-light -- --port 8081 --verbose
[PM2][ERROR] Permission denied, to give access to current user:
$ sudo chown vagrant:vagrant /home/vagrant/.pm2/rpc.sock /home/vagrant/.pm2/pub.sock
vagrant@vagrant:~$
```


#### Redis Setup(optional)

(Redis Ubuntu 14) [https://hostpresto.com/community/tutorials/how-to-install-and-configure-redis-on-ubuntu-14-04/]

#### Nginx setup

##### Alternative to PM2

[https://hackernoon.com/making-node-js-service-always-alive-on-ubuntu-server-e20c9c0808e4](https://hackernoon.com/making-node-js-service-always-alive-on-ubuntu-server-e20c9c0808e4)
