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

