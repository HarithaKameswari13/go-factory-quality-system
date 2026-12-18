# Go Factory Quality System

A small factory quality-check backend built with **Go, gRPC, REST, MySQL and Docker Compose**.

A machine sends a measurement (for example, the torque of a wheel bolt). The system checks whether the value is inside the allowed range and saves the result in MySQL.

## Services

| Service | What it does | Technology |
|---|---|---|
| Receiver | Receives measurements over REST, asks the Checker, saves results | Go, Gorilla Mux |
| Checker | Checks a value against the allowed range for its component | Go, gRPC |
| MySQL | Stores all measurement results | MySQL 8.4 |

## Architecture

```text
          Client (machine)
                |
                | POST /measurements (JSON)
                v
+--------------- Receiver ---------------+          +------------ Checker ------------+
|                                        |          |                                 |
|   HTTP handler  ---- request --------> |--gRPC--->|   CheckMeasurement              |
|   (receiveMeasurement)  <-- result --- |<---------|   - looks up the allowed range  |
|        |                               |          |   - returns valid / invalid     |
|        | put result in channel         |          |                                 |
|        v                               |          |                                 |
|   Go channel (in-memory  queue )    |             |                                 |
|        |                               |          |                                 |
|        v                               |          |                                 |
|   Worker goroutines (x3)               |          +---------------------------------+
|                                        |
+--------+-------------------------------+
         |
         | INSERT
         v
+------------ MySQL ------------+
|   table: measurements         |
+-------------------------------+
```

## How a measurement is processed

1. The client sends a measurement to `POST /measurements`.
2. The handler calls the Checker service over gRPC.
3. The Checker compares the value with the allowed range for that component and returns valid or invalid.
4. The handler puts the result into a Go channel and returns the check result to the client.
5. Worker goroutines take results from the channel and save them to MySQL concurrently.

## Concurrency

At startup, the Receiver creates a buffered channel (`QUEUE_SIZE`) and starts several worker goroutines (`WORKERS`).

The handler does not write to the database itself. It puts the result into the channel, and the worker goroutines save results to MySQL in parallel. This way, the client does not wait for the database write.

## gRPC contract

The Receiver and the Checker communicate through the contract in `proto/checker.proto`:

```proto
service Checker {
    rpc CheckMeasurement (CheckRequest) returns (CheckResponse);
}

message CheckRequest  { string component = 1; double value = 2; }
message CheckResponse { bool valid = 1; }
```

The generated Go code is in `internal/checkerpb/`.

## Allowed ranges

The ranges are defined in the Checker service:

| Component | Min | Max |
|---|---:|---:|
| `wheel_bolts` | 20 | 25 |
| `battery` | 20 | 25 |

An unknown component is treated as invalid.

## Database

Table `measurements` (created by `db/init.sql`):

| Column | Meaning |
|---|---|
| `id` | auto-increment ID |
| `vin` | vehicle identification number |
| `component` | component name |
| `measured_value` | the measured value |
| `is_valid` | result of the check |
| `checked_at` | time the result was saved |

There is an index on `(vin, checked_at)` to find a vehicle's measurements quickly.

## API

### `POST /measurements`

Request:

```json
{
  "vin": "VIN123",
  "component": "wheel_bolts",
  "value": 22
}
```

Response (valid measurement):

```json
{ "valid": true }
```

Errors:
- `400` – invalid JSON
- `500` – the Checker service could not be reached

## Run it

```bash
cp .env.example .env        # Windows PowerShell: Copy-Item .env.example .env
docker compose up --build
```

The Receiver listens on `http://localhost:8080`, the Checker on port `50051`.

Example:

```bash
curl -X POST http://localhost:8080/measurements \
  -H "Content-Type: application/json" \
  -d '{"vin":"VIN123","component":"wheel_bolts","value":22}'
```

Stop:

```bash
docker compose down        # keep the data
docker compose down -v     # also delete the database volume
```

## Project structure

```text
cmd/receiver/main.go      Receiver service (REST, channel, worker goroutines)
cmd/checker/main.go       Checker service (gRPC)
proto/checker.proto       gRPC contract
internal/checkerpb/       generated gRPC code
db/init.sql               database table
docker-compose.yml        runs MySQL, Checker and Receiver
Dockerfile
.env.example
```

## Known limitations and next steps

- **Data can be lost:** the channel is in memory. If the Receiver crashes, results still in the channel are lost, and a failed database insert is only logged. Next step: use Kafka instead of the channel.
- **Invalid results return `{}`:** the generated Protobuf struct uses `omitempty`, so `valid: false` is left out of the JSON response.
- **No encryption between services:** the gRPC connection uses `grpc.WithInsecure()`. Fine for local use; production would use TLS.
- **No read endpoint yet:** a `GET /cars/{vin}/history` endpoint would show all measurements of one vehicle.
