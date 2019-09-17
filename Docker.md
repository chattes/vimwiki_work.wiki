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

#### Multiple DockerFiles

Arrange as so:

docker-compose.yml
docker
├── web
│   └── Dockerfile
└── db
    └── Dockerfile

Then provide the path in docker-compose.yml

```
version: '3'
services:
  web:
    # will build ./docker/web/Dockerfile
    build: ./docker/web
    ports:
     - "5000:5000"
    volumes:
     - .:/code
  db:
    # will build ./docker/db/Dockerfile
    build: ./docker/db
    ports:
      - "3306:3306"
  redis:
    # will use docker hub's redis prebuilt image from here:
    # https://hub.docker.com/_/redis/
    image: "redis:alpine"
```
