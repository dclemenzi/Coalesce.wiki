## List Mounts

    docker inspect -f {{.Mounts}} [container id]

## Exec Bash

    docker exec -it [container id] bash

## Build

    docker build -t coalesce .

## Run

     winpty docker run -it -p 8993:8993 -p 8181:8181 coalesce

## Add Packages

    apk add --update curl
    apk add rpm