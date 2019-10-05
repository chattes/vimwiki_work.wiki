[###](###) Docker Notes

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


#### Example - NodeJS + Raspberyy pi

A very simple Dockerfile example to build a nodeJS container for raspberrypi
and run a global npm node command


```

FROM arm32v7/node:10.6.0
# RUN apk add --virtual .build-dependencies curl make
RUN apt-get install make curl

## Set npm path

ENV NPM_CONFIG_PREFIX=/home/node/.npm-global

## Set npm in OS Path
ENV PATH="/home/node/.npm-global/bin:${PATH}"
WORKDIR /app


## Change user to node user- Never run as root
USER node
COPY zurich_switzerland.mbtiles /app
RUN npm install -g pm2 tileserver-gl-light
CMD tileserver-gl-light

```
