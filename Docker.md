## Docker Notes

#### Cleanup

```
docker system prune
$ docker system prune -a --volumes
$ docker image prune
$ docker container prune
$ docker volume prune
$ docker network prune
```

#### Remove All Images

```
docker rmi $(docker images -q)
```
