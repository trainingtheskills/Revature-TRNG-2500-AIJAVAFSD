# Kafka CLI commands: e-commerce order flow

Jan 1, 2027 · Ashu

## What is a topic in Apache Kafka?

A topic is a logical channel where Kafka stores and organizes related messages (also called events or records). Think of it as a table in a database, or a folder of related messages. Producers send messages to a topic, and consumers read messages from it.

### Example: an e-commerce order

1. A customer places an order in the e-commerce application.
2. The Order Service publishes the event to Kafka.
3. Kafka stores the event in one partition of the `orders` topic.
4. The Payment Service consumes the event.
5. The Notification Service consumes the same event.

![Order Service publishes to the orders topic with partitions 0 and 1, read by the Payment and Notification services](kafka-architecture.png)

Each part of this architecture has a CLI equivalent:

| Architecture part | CLI equivalent |
| --- | --- |
| Kafka cluster | One local broker, started with `kafka-server-start.sh` |
| Topic `orders`, partitions 0 and 1 | `kafka-topics.sh --create --partitions 2` |
| Order Service (producer) | `kafka-console-producer.sh` |
| Payment Service consumer | `kafka-console-consumer.sh --group payment-service` |
| Notification Service consumer | `kafka-console-consumer.sh --group notification-service` |

## Open the Kafka installation directory

Run every command from the Kafka folder. On macOS:

```bash
cd ~/kafka_2.13-4.4.0
ls bin
```

`ls bin` lists the available command-line tools. To run them from any folder, define `KAFKA_HOME` and use the full path:

```bash
export KAFKA_HOME=~/kafka_2.13-4.4.0
$KAFKA_HOME/bin/kafka-topics.sh --version
```

The variable lasts only for the current terminal. Add the `export` line to `~/.zshrc` to keep it.

## Start the Kafka broker (KRaft)

Kafka must be running before any other command works. It needs Java 17 or later.

**First run only:** format the storage directory. Skip this if it is already formatted.

```bash
KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"
bin/kafka-storage.sh format --standalone -t $KAFKA_CLUSTER_ID -c config/server.properties
```

**Every run:** start the broker and keep this terminal open.

```bash
bin/kafka-server-start.sh config/server.properties
```

Clients connect to `localhost:9092` by default.

## Manage the orders topic

### Create the topic

The architecture has Partition 0 and Partition 1, so create `orders` with two partitions:

```bash
bin/kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --create \
  --topic orders \
  --partitions 2 \
  --replication-factor 1
```

| Option | Meaning |
| --- | --- |
| `--bootstrap-server` | Address of a Kafka broker to connect to |
| `--create` | Create a new topic |
| `--topic` | Topic name |
| `--partitions` | Number of partitions; numbering starts at 0 |
| `--replication-factor` | Copies of each partition; cannot exceed the number of brokers, so 1 here |

### List all topics

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 --list
```

The list should include `orders`.

### Describe the topic

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic orders
```

Check these fields in the output:

| Field | Meaning | Expected here |
| --- | --- | --- |
| PartitionCount | Number of partitions | 2 |
| ReplicationFactor | Copies of each partition | 1 |
| Partition | One row per partition | 0 and 1 |
| Leader | Broker handling reads and writes | 1, the only broker |
| Replicas | Brokers that hold a copy | 1 |
| Isr | In-sync replicas: copies that are up to date | 1 |

## Produce messages as the Order Service

The console producer plays the Order Service. Giving each message a key decides its partition: messages with the same key always go to the same partition, as long as the partition count does not change.

Open a second terminal and start the producer:

```bash
bin/kafka-console-producer.sh \
  --bootstrap-server localhost:9092 \
  --topic orders \
  --reader-property parse.key=true \
  --reader-property key.separator=:
```

Enter these six messages, one per line. The text before the colon is the key (the order number), and the rest is the value.

```text
101:Order-101, Laptop, 55000
102:Order-102, Mobile, 25000
103:Order-103, Keyboard, 1500
104:Order-104, Monitor, 12000
101:Order-101, address updated
102:Order-102, address updated
```

With two partitions, these keys give the layout in the architecture:

| Partition 0 | Partition 1 |
| --- | --- |
| Message 1 (key 101) | Message 2 (key 102) |
| Message 3 (key 103) | Message 4 (key 104) |
| Message 5 (key 101) | Message 6 (key 102) |

Press Ctrl+C to exit the producer.

### Produce without keys

For a quick test, leave out both `--reader-property` lines and type only the values:

```bash
bin/kafka-console-producer.sh --bootstrap-server localhost:9092 --topic orders
```

Kafka then picks the partition itself. A handful of messages may all land in the same one, so use keys to reproduce the layout above.

## Consume messages as the Payment and Notification services

Give each service its own consumer group. Every group receives all the messages, so both services see every order. Two consumers in the same group would split the messages instead.

### Payment Service

In a third terminal:

```bash
bin/kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic orders \
  --group payment-service \
  --from-beginning \
  --formatter-property print.partition=true \
  --formatter-property print.key=true
```

### Notification Service

In a fourth terminal:

```bash
bin/kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic orders \
  --group notification-service \
  --from-beginning \
  --formatter-property print.partition=true \
  --formatter-property print.key=true
```

### Expected output in both terminals

```text
Partition:0	101	Order-101, Laptop, 55000
Partition:0	103	Order-103, Keyboard, 1500
Partition:0	101	Order-101, address updated
Partition:1	102	Order-102, Mobile, 25000
Partition:1	104	Order-104, Monitor, 12000
Partition:1	102	Order-102, address updated
```

Kafka keeps messages in order within a partition, not across partitions. Partition 1 may therefore appear first, or the two may be mixed.

`--from-beginning` applies only when the group has no saved position. A restarted consumer continues from where its group stopped.

### Read a single partition

To see only Partition 0, without a group:

```bash
bin/kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic orders \
  --partition 0 \
  --offset earliest
```

Press Ctrl+C to stop any consumer.

## Check that both services are keeping up

Kafka tracks each group’s position separately, so one service can fall behind without affecting the other.

```bash
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --list

bin/kafka-consumer-groups.sh \
  --bootstrap-server localhost:9092 \
  --describe \
  --group payment-service
```

After the six messages are consumed, each partition should show:

| PARTITION | CURRENT-OFFSET | LOG-END-OFFSET | LAG |
| --- | --- | --- | --- |
| 0 | 3 | 3 | 0 |
| 1 | 3 | 3 | 0 |

LAG is the number of messages the group has not yet processed.

### See lag in action

1. Stop the Notification Service consumer with Ctrl+C.
2. Start the keyed producer again and send `103:Order-103, address updated`.
3. Describe both groups. `notification-service` shows a lag of 1 on Partition 0; `payment-service` returns to 0 within a few seconds.
4. Restart the Notification Service consumer. It receives only the missed message.

## Delete the topic and stop Kafka

Stop the producer and both consumers first. Deleting a topic permanently removes all its messages.

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 --delete --topic orders
```

Then press Ctrl+C in the broker terminal.

## Windows commands

In Command Prompt, use the `.bat` files in `bin\windows` and put each command on one line. The options are the same.

```text
bin\windows\kafka-server-start.bat config\server.properties

bin\windows\kafka-topics.bat --create --topic orders --bootstrap-server localhost:9092 --partitions 2 --replication-factor 1

bin\windows\kafka-topics.bat --list --bootstrap-server localhost:9092

bin\windows\kafka-topics.bat --describe --topic orders --bootstrap-server localhost:9092

bin\windows\kafka-console-producer.bat --topic orders --bootstrap-server localhost:9092 --reader-property "parse.key=true" --reader-property "key.separator=:"

bin\windows\kafka-console-consumer.bat --topic orders --group payment-service --from-beginning --bootstrap-server localhost:9092

bin\windows\kafka-console-consumer.bat --topic orders --group notification-service --from-beginning --bootstrap-server localhost:9092

bin\windows\kafka-topics.bat --delete --topic orders --bootstrap-server localhost:9092
```

## Common problems

| Problem | Fix |
| --- | --- |
| Connection to `localhost:9092` fails | Start the broker and keep its terminal open |
| Broker stops and reports missing `meta.properties` | Run the first-run format step |
| Topic `orders` already exists with 3 partitions | Delete and recreate it with 2; Kafka cannot reduce a partition count |
| Consumer shows no old messages | The group has already read them; use a new group name with `--from-beginning` |
| `--reader-property` or `--formatter-property` is not recognized | Kafka is older than 4.2; use `--property` instead |

## Sources

- [Apache Kafka 4.4 quick start](https://kafka.apache.org/44/getting-started/quickstart/)
- [Apache Kafka 4.2 upgrade notes: renamed CLI options](https://kafka.apache.org/42/getting-started/upgrade/)
