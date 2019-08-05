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
    find /var/log/nginx/ -type f -name error.log | xargs grep "Citadel denies access:" | grep -v oedevnode02.dev.oedl.tradoc.army.mil | uniq