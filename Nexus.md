Deploying Artifact

    mvn deploy:deploy-file -DgroupId=mil.nga.giat  -DartifactId=gt-elasticsearch   -Dversion=2.13.0   -Dpackaging=jar   -Dfile=elasticgeo-2.13.0.jar   -DrepositoryId=nexus-public   -Durl=http://incadencenexus.incadencecorp.com:8081/nexus/content/repositories/thirdparty/

Starting Service 

    systemctl start nexus

Resetting Root Password

https://linuxconfig.org/recover-a-forgotten-root-password-on-redhat-7-linux-selinux-system

