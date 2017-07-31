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

### SQL / Protect

1. yum install ppas95-server-sqlprotect
1. /bin/psql -U enterprisedb -d coalesce -f "/usr/ppas-9.5/share/contrib/sqlprotect.sql"
1. /bin/psql -U enterprisedb -d coalesce -tAc "select sqlprotect.protect_role('<username>');"
1. Enable SQL / Protect in postgresql.conf

    edb_sql_protect.enabled = on
    edb_sql_protect.level = learn

https://www.enterprisedb.com/docs/en/9.5/asguide/EDB_Postgres_Advanced_Server_Guide.1.29.html

### Add Search Path

    SELECT set_config(
        'search_path', 
        current_setting('search_path') || ', <schema>', 
        false) 
    WHERE current_setting('search_path') !~ '(^|, ?)<schema>(,|$)';

The above code will only modify the current sessions. To persist the change call: 

  ALTER DATABASE <database> SET search_path FROM CURRENT;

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

## User's Privileges

Query:

    select table_name, grantee, privilege_type from information_schema.role_table_grants where table_schema='coalesce';
    select routine_name, grantee, privilege_type from information_schema.role_routine_grants where routine_schema = 'coalesce';

Set: 

    REVOKE ALL ON SCHEMA :myschema FROM :myuser;
    GRANT USAGE ON SCHEMA :myschema TO :myuser;
    GRANT USAGE ON SCHEMA postgis TO :myuser;

    ALTER DEFAULT PRIVILEGES IN SCHEMA :myschema REVOKE ALL ON FUNCTIONS FROM :myuser;
    ALTER DEFAULT PRIVILEGES IN SCHEMA :myschema GRANT EXECUTE ON FUNCTIONS TO :myuser;
    ALTER DEFAULT PRIVILEGES IN SCHEMA :myschema REVOKE ALL ON TABLES FROM :myuser;
    ALTER DEFAULT PRIVILEGES IN SCHEMA :myschema GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO :myuser;
    




