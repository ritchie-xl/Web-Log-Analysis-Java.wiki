# Start Kafka Server
```
bin/kafka-server-start.sh config/server.properties
```

# Create Topic
```
bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test
```

# List all topics
```
bin/kafka-topics.sh --list --zookeeper localhost:2181
```

# Delete topic
```
bin/kafka-run-class.sh kafka.admin.DeleteTopicCommand --zookeeper localhost:2181 --topic test
```

# Start a producer
```
bin/kafka-console-producer.sh --broker-list localhost:9092 --topic test 
```

# Start a consumer
```
bin/kafka-console-consumer.sh --zookeeper localhost:2181 --topic test --from-beginning
```
