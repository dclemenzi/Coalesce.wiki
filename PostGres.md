# PostGres

Use the following artifact to connect a Coalesce application to a Postgres data store. 

    <artifact>
        <groupId>com.incadencecorp.coalesce</groupId>
        <artifactId>coalesce-framework-persister-postgresql</artifactId>
        <version>...</version>
    </artifact>

## Community Installation

1. yum install postgresql94-server, postgresql94-contrib, postgis2_94
1. /usr/pgsql-9.4/bin/postgresql94-setup initdb

## EDB Installation

1. yum install ppas95-server
1. /usr/lib/systemd/system/ppas-9.5.sh initdb

### Postgis Extension (Enabling Geo-spatial Queries) 

1. yum install ppas94-postgis # (or postgis2_94 for community version)
1. /bin/psql -U enterprisedb -d coalesce -tAc "CREATE EXTENSION postgis";
1. /bin/psql -U enterprisedb -d coalesce -tAc "CREATE EXTENSION postgis_topology";
1. Add postgis to the search path

http://postgis.net/install/

### SQL / Protect

1. yum install ppas95-server-sqlprotect
1. /bin/psql -U enterprisedb -d coalesce -f "/usr/ppas-9.5/share/contrib/sqlprotect.sql"
1. /bin/psql -U enterprisedb -d coalesce -tAc "select sqlprotect.protect_role('<username>');"
1. Enable SQL / Protect in postgresql.conf

    edb_sql_protect.enabled = on
    edb_sql_protect.level = learn

https://www.enterprisedb.com/docs/en/9.5/asguide/EDB_Postgres_Advanced_Server_Guide.1.29.html

### pgAgent

1. yum install ppas95-pgagent
1. /bin/psql -U enterprisedb -d coalesce -f "/usr/share/ppas95-pgagent-3.4.1/pgagent.sql"
1. systemctl start ppas95-pgagent

https://www.enterprisedb.com/docs/en/9.5/instguide/EDB_Postgres_Advanced_Server_Installation_Guide.1.51.html
https://www.enterprisedb.com/docs/en/9.5/instguide/EDB_Postgres_Advanced_Server_Installation_Guide.1.31.html#

### rsyslog

1. vim postgresql.conf
1. Modify log_destination = 'syslog'
1. vim /etc/rsyslog.conf
1. Add local0.* /var/log/ppas

https://www.postgresql.org/docs/9.1/static/runtime-config-logging.html

### Audit

<pre>
edb_audit = 'xml'           # none, csv or xml

# These are only used if edb_audit is not none:
#edb_audit_directory = 'edb_audit'  # Directory where log files are written
                    # Can be absolute or relative to PGDATA

edb_audit_filename = 'audit-%Y-%m-%d_%H%M%S%3N' # Audit file name pattern.
                    # Can include strftime() escapes

edb_audit_rotation_day =  'every'   # Automatic rotation of logfiles based
                    # on day of week. none, every, sun,
                    # mon, tue, wed, thu, fri, sat

edb_audit_rotation_size =  75       # Automatic rotation of logfiles will
                    # happen after this many megabytes (MB)
                    # of log output.  0 to disable.

edb_audit_rotation_seconds =  0     # Automatic log file rotation will
                    # happen after this many seconds.

#edb_audit_connect = 'failed'       # none, failed, all
#edb_audit_disconnect = 'none'      # none, all
edb_audit_statement =  'all'    # none, dml, ddl, select, error, rollback, all
</pre>

Nagios command to check for schema changes

    ./check_log_ext -i -F /db/edb_audit/test.xml -O test.xml -q statement:.*((create|drop|alter).*(function|procedure|package|trigger)|(enable|disable).*trigger)


## Add Search Path

    SELECT set_config(
        'search_path', 
        current_setting('search_path') || ', <schema>', 
        false) 
    WHERE current_setting('search_path') !~ '(^|, ?)<schema>(,|$)';

The above code will only modify the current sessions. To persist the change call: 

  ALTER DATABASE <database> SET search_path FROM CURRENT;

## Change PGDATA

Create /etc/systemd/system/${service_name}.service.d/custom.conf and add the following: 

    Environment=PGDATA=<%= @config_loc %>
    PIDFile=<%= @config_loc %>/postmaster.pid

## Removing Password Prompt

### Option 1

Add the following line to pg_bha.conf

    local       all     all                 peer map=coalesce-map

And then map the root user or any user to a database account by modifying pg_ident.conf

    # MAPNAME       SYSTEM-USERNAME         PG-USERNAME
    coalesce-map  root    enterprisedb


### Option 2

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

    CREATE SCHEMA IF NOT EXISTS :myschema AUTHORIZATION :myowner;

    GRANT USAGE ON SCHEMA :myschema TO :myuser;

    ALTER DEFAULT PRIVILEGES IN SCHEMA :myschema GRANT EXECUTE ON FUNCTIONS TO :myuser;
    ALTER DEFAULT PRIVILEGES IN SCHEMA :myschema GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO :myuser;
    
    REVOKE EXECUTE ON ALL FUNCTIONS IN SCHEMA audit FROM PUBLIC;

## Exists Queries

    SELECT EXISTS (SELECT 0 FROM information_schema.schemata WHERE schema_name = '<schema name>');
    SELECT EXISTS (SELECT 0 FROM pg_class WHERE relname = '<table name>');
    SELECT EXISTS (SELECT 0 FROM pg_event_trigger WHERE evtname = '<trigger name');

These queries can be used within puppet using the unless property:

    unless => "psql -U ${user} -d ${database} -tAc \"<Query>\" | grep -q 't'",




