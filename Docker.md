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

## Test Bed

     winpty docker run -it --name testbed -v /c/Users/Derek\ Clemenzi/Documents/oe-bdp/rpm/rpm-karaf/target:/opt/rpm centos
    adduser oe_admin
    groupadd bdp_users
    