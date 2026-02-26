# Kafka Spring Cloud Stream

A Spring Boot application for real-time event streaming with Apache Kafka and Spring Cloud Stream.

## Prerequisites

- Java 17+
- Maven 3.8+
- Apache Kafka running on `localhost:9092`

## Run

```bash
# Start Zookeeper
bin/zookeeper-server-start.sh config/zookeeper.properties

# Start Kafka
bin/kafka-server-start.sh config/server.properties

# Run the app
mvn spring-boot:run
```

## Endpoints

| Method | URL | Description |
|--------|-----|-------------|
| GET | `/publish?name=P1&topic=page-events` | Publish a page event to Kafka |
| GET | `/analytics` | Live SSE stream of page view counts |

## Live Dashboard

Open `http://localhost:8080/analytics.html` in your browser to see the real-time chart.

## How It Works

1. Events are published to a Kafka topic via `StreamBridge`
2. A `KStream` function processes events and computes windowed counts (5s windows)
3. Results are stored in a Kafka state store called `count-store`
4. The `/analytics` endpoint queries the store every second and streams results via SSE
5. The frontend renders live data using **SmoothieJS**
