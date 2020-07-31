./kafka-consumer-groups.sh --bootstrap-server broker:9092 --describe --group Spider

./kafka-consumer-groups.sh --bootstrap-server broker:9092 --describe --group spider-drone

./kafka-consumer-groups.sh --bootstrap-server broker:9092 --topic spider.results --group Spider

./kafka-consumer-groups.sh --bootstrap-server broker:9092 --list

./kafka-topics.sh --zookeeper zookeeper:2181 --list

./kafka-topics.sh --zookeeper zookeeper:2181 --delete --topic spider.*


./kafka-configs.sh --zookeeper zookeeper:2181 --entity-type topics  --describe

./kafka-run-class.sh kafka.tools.ConsumerOffsetChecker --group Spider --zookeeper zookeeper:2181 --topic spider.*

kafka-topics.sh --alter --zookeeper zookeeper:2181 --topic spider.session --partitions 20

kafka-topics.sh --zookeeper zookeeper:2181 --delete --topic spider.session

 ./kafka-consumer-groups.sh --bootstrap-server broker:9092 --describe --group NGRAMS | sed -e "s#/# #" | sort -k 8 -k 7

## Reset Offset

    ./kafka-consumer-groups.sh --bootstrap-server dspcnode01:9092 --group ingest --topic oedocument --reset-offsets --to-earliest --execute
