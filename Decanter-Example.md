## Connecting 

1. Start testbed CentOS VM. 
1. Attach w/ Putty
1. systemctl start docker

## Creating Docker Images

1. docker pull elasticsearch:5.4.0
1. docker run --name rbcf-elasticsearch -p 9200:9200 -p 9300:9300 -d elasticsearch:5.4.0 -E "http.host=0.0.0.0" -E "transport.host=0.0.0.0"
1. docker pull kibana:5.4.0
1. docker run --name rbcf-kibana --link rbcf-elasticsearch:elasticsearch -p 5601:5601 -d kibana:5.4.0

## Installing

1. feature:repo-add mvn:org.apache.karaf.decanter/apache-karaf-decanter/1.3.0/xml/features
1. feature:install decanter-appender-elasticsearch-rest
1. feature:install decanter-collector-log

## Starting

1. docker container ls -a 
1. docker start <kibana:5.1.1   ID> <elasticsearch:5.1.1-alpine   ID>
1. http://localhost:5601/app/kibana
1. Start Karaf

http://roboconf.net/en/user-guide-snapshot/tutorial-monitoring-roboconf-with-apache-decanter.html

## Elastic Search Health

    curl -XGET 'http://localhost:9200/_cluster/health'

## Parsing Strings

    def field = doc['renderedMessage'].value;
    if (field != null) {
      def matcher = /(?<=NLP=)[^,]*/.matcher(field);
      if (matcher.find()) 
      {  
        if (matcher.groupCount() >= 1)
        {
          return matcher.group(matcher.groupCount());
        }
        else
        {
          return matcher.group();
        }
      }
      return "No match";
    }
    return "No field";
