# Solace Assignment

This project implements two Java 17 services using Solace PubSub+ and the JCSMP API:
- Logging Service
- Dummy Request/Response Service

Communication is tested against a local Solace broker.

## Project Structure

- `common`:
  - shared Solace configuration loader
  - shared topic parsing utilities
- `logging-service`:
  - consumes messages from topic or queue
  - logs message details in pipe-separated format
- `dummy-rr-service`:
  - consumes request messages from topic or queue
  - republishes payload to response topic by changing only topic message code (`request` -> `response`)

## Topic Contract

Topic format:

`test/<department>/<application>/<messageCode>/<trackingid>/<phonenumber>/<consumerid>(optional)/<status>(optional)`

Examples:
- `test/booking/checkeligbility/request/trck123/788889880/success`
- `test/booking/checkeligbility/request/trck123/788889880/consumer01/success`

## Logging Format

Each log line is written as:

`BrokerReceiveTimestamp | LoggerReceiveTimeStamp | Application | MessageCode | TrackingId | PhoneNumber | ConsumerId | Status`

Log file path:
- `logs/request-log.csv`

Notes:
- the file is append-only
- header is written once when file is created

## Prerequisites

- Java 17
- Maven 3.9+
- Local Solace PubSub+ broker running
- Target Message VPN available (default used here)

## Configuration

Edit these files:
- `logging-service/src/main/resources/application.properties`
- `dummy-rr-service/src/main/resources/application.properties`

Common Solace settings:
- `solace.host=127.0.0.1:55555`
- `solace.vpn=default`
- `solace.username=admin`
- `solace.password=admin`

### Topic Mode

- Logging service:
  - `service.subscriptionTopic=test/>`
  - `service.queueName=` (empty)
- Dummy RR service:
  - `service.requestSubscription=test/*/*/request/*/*/>`
  - `service.requestQueueName=` (empty)

### Queue Mode

- Logging service:
  - `service.queueName=logging.q`
- Dummy RR service:
  - `service.requestQueueName=dummy.request.q`

Required queue subscriptions in Solace:
- `logging.q` -> `test/>`
- `dummy.request.q` -> `test/*/*/request/*/*/>`

## Build

```bash
mvn clean package
```

If `mvn` is not in PATH on Windows:

```powershell
& "C:\Users\tanka\apache-maven-3.9.16\bin\mvn.cmd" clean package
```

## Run

Run each service in a separate terminal:

```bash
java -jar logging-service/target/logging-service-1.0.0.jar
java -jar dummy-rr-service/target/dummy-rr-service-1.0.0.jar
```

Expected startup output:
- logging service: consuming from configured topic or queue
- dummy RR service: listening on configured topic or queue

## End-to-End Verification

1. Start both services.
2. Publish a request message to topic:
   - `test/booking/checkeligbility/request/trck123/788889880/success`
3. Verify response published to:
   - `test/booking/checkeligbility/response/trck123/788889880/success`
4. Verify CSV log append:

```powershell
Get-Content "logs/request-log.csv"
```

## Quick Start: Topic Mode (Step-by-Step)

1. Configure topic mode:
   - `logging-service/src/main/resources/application.properties`
     - `service.subscriptionTopic=test/>`
     - `service.queueName=`
   - `dummy-rr-service/src/main/resources/application.properties`
     - `service.requestSubscription=test/*/*/request/*/*/>`
     - `service.requestQueueName=`

2. Build:

```powershell
& "C:\Users\tanka\apache-maven-3.9.16\bin\mvn.cmd" clean package
```

3. Run services in separate terminals:

```powershell
java -jar logging-service/target/logging-service-1.0.0.jar
```

```powershell
java -jar dummy-rr-service/target/dummy-rr-service-1.0.0.jar
```

4. In Solace Try-Me, publish to topic:
   - Topic: `test/booking/checkeligbility/request/trck123/788889880/success`
   - Payload: any text/json

5. Verify:
   - response topic appears as `test/booking/checkeligbility/response/trck123/788889880/success`
   - log file appends row:

```powershell
Get-Content "logs/request-log.csv"
```

## Quick Start: Queue Mode (Step-by-Step)

1. Create queues in Solace UI:
   - `logging.q`
   - `dummy.request.q`

2. Add queue subscriptions in Solace UI:
   - `logging.q` -> `test/>`
   - `dummy.request.q` -> `test/*/*/request/*/*/>`

3. Configure queue mode:
   - `logging-service/src/main/resources/application.properties`
     - `service.queueName=logging.q`
   - `dummy-rr-service/src/main/resources/application.properties`
     - `service.requestQueueName=dummy.request.q`

4. Build:

```powershell
& "C:\Users\tanka\apache-maven-3.9.16\bin\mvn.cmd" clean package
```

5. Run services in separate terminals:

```powershell
java -jar logging-service/target/logging-service-1.0.0.jar
```

```powershell
java -jar dummy-rr-service/target/dummy-rr-service-1.0.0.jar
```

6. In Solace Try-Me, publish to topic (not queue):
   - Topic: `test/booking/checkeligbility/request/trck123/788889880/success`
   - Delivery mode: `Persistent`

7. Verify:
   - dummy service consumes from `dummy.request.q`
   - response topic is published with `request -> response`
   - CSV log appends row

## Troubleshooting

- `Unknown Queue (503)`:
  - create the queue in Solace and add required subscription.
- `Cannot write log line`:
  - close `logs/request-log.csv` in Excel/editor and retry.
- `invalid target release: 17`:
  - make sure Java 17 is active in current terminal.
