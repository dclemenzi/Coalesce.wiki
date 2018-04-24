## Connecting 

1. Start testbed CentOS VM. 
1. Attach w/ Putty
1. systemctl start docker

## Creating Docker Images

1. docker pull elasticsearch:5.1.1-alpine
1. docker run --name rbcf-elasticsearch -p 9200:9200 -d elasticsearch:5.1.1-alpine -E "http.host=0.0.0.0" -E "transport.host=127.0.0.1"
1. docker pull kibana:5.1.1
1. docker run --name rbcf-kibana --link rbcf-elasticsearch:elasticsearch -p 5601:5601 -d kibana:5.1.1

## Starting

1. docker container ls -a 
1. docker start <kibana:5.1.1   ID> <elasticsearch:5.1.1-alpine   ID>
1. http://localhost:5601/app/kibana
1. Start Karaf

http://roboconf.net/en/user-guide-snapshot/tutorial-monitoring-roboconf-with-apache-decanter.html

## Elastic Search Health

    curl -XGET 'http://localhost:9200/_cluster/health'
