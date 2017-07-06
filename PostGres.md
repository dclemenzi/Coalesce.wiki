# PostGres

Use the following artifact to connect a Coalesce application to a Postgres data store. 

    <artifact>
        <groupId>com.incadencecorp.coalesce</groupId>
        <artifactId>coalesce-framework-persister-postgresql</artifactId>
        <version>...</version>
    </artifact>

## Installation

1. yum install ppas94
1. /sbin/service ppas-9.4 initdb

### Postgis Extension (Enabling Geo-spatial Queries) 

1. yum install ppas94-postgis
1. psql -U enterprisedb coalesce
1. CREATE EXTENSION postgis;

http://postgis.net/install/

## Removing Password Prompt

The file .pgpass in a user's home directory or the file referenced by PGPASSFILE can contain passwords to be used if the connection requires a password (and no password has been specified otherwise). On Microsoft Windows the file is named %APPDATA%\postgresql\pgpass.conf (where %APPDATA% refers to the Application Data subdirectory in the user's profile).
This file should contain lines of the following format:

    hostname:port:database:username:password

https://www.postgresql.org/docs/current/static/libpq-pgpass.html

## Configuring SSL 

https://www.postgresql.org/docs/9.1/static/ssl-tcp.html

## Uninstall

Confirm Postgres is installed
 
    rpm -qa | grep ppas

Stop the service

    systemctl stop ppas-9.5.service

Uninstall

    yum erase ppas*
    rm -rf /var/lib/ppas/9.5






