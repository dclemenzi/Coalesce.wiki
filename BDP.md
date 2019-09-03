#Undepoy RDAs

* ssh oedevnode02
* sudo bash
* /var/bdp/bin/undeploy-all.py
* systemctl stop rda-deployer
* psql -U postgres -d rda -p 5432 -h oedevnode00 -U rda_user
* delete from tracked_property;
* delete from component
* \q
* systemctl start rda-deployer
* /var/bdp/bin/deploy.py

# Audit Access Denied
    find /var/log/nginx/ -type f -name error.log | xargs grep "Citadel denies access:" | uniq

# Access Log
## Who
    find /var/log/nginx/ -type f -name "access.*" | xargs zgrep -v oedevnode | grep CN | sed -E "s/.*CN=(.+?),OU=.*/\\1/g" | sort | uniq
azdemo

## What
    find /var/log/nginx/ -type f -name "access.*" | xargs zgrep -v oedevnode | grep CN | sed -E "s/.*CN=(.+?),OU=.*with request \"(.+?)HTTP.*/\\1: \\2/g" | sort | uniq
## When
    find /var/log/nginx/ -type f -name access.log | xargs zgrep -v oedevnode | grep CN | sed -E "s/\[(.+?)\].*CN=(.+?),OU=.*with request \"(.+?)HTTP.*/\\1 \\2: \\3/g"    

# Ingest Errors
    find /opt/ingestor/logs -type f -name ingest.log | xargs grep '(FAILED) Processing:' | sed -E "s/.*Processing: (.+) Reason: (.+)/\\1 \\2/g" | sort | uniq

    find /opt/ingestor/logs -type f -name ingest.log | xargs grep '(FAILED) Processing:' | sed -E "s/.*Processing: .*\/\/(.+)\/.* Reason: (.+)/\\1 \\2/g" | sort | uniq

