## List Mounts

    docker inspect -f {{.Mounts}} [container id]

## Exec Bash

    docker exec -it [container id] bash

## Build

    docker build -t ddf-dist .

## Run

     winpty docker run -it -p 8993:8993 -p 8181:8181 ddf-dist