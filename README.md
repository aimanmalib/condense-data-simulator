# Condense Data Simulator

Publishes synthetic JSON records to a Kafka topic at a fixed interval, so you can build and test a Condense pipeline before real devices are connected. One process runs one simulator, picked with an environment variable.

## Run it

```bash
npm install
# set the variables below in .env or the environment
node index.js
```

With Docker:

```bash
docker build -t condense-data-simulator .
docker run --env-file .env condense-data-simulator
```

## Configuration

| Variable | Required | Default | Meaning |
|---|---|---|---|
| `DATA_SIMULATOR` | yes | (off) | Must be `true`, otherwise the process logs "Data Simulator is disabled" and publishes nothing. |
| `KAFKA_BOOTSTRAP_SERVER_URL` | yes, outside the cluster | `my-cluster-kafka-bootstrap.kafka:9092` | One broker address. The default is an in-cluster Kubernetes service name, so set this wherever else you run it. |
| `KAFKA_USERNAME` / `KAFKA_PASSWORD` | yes | | SASL credentials. The client always uses `scram-sha-512`. |
| `PUBLISH_TOPIC` | yes | | Topic the records are written to. |
| `INTERVAL_MS` | no | `2000` | Milliseconds between rounds. The first five simulators send one record per round; the six from fleet tracking down send one record per vehicle, five per round. |
| `ENABLE_LOGGING` | no | | `all`; `disable` or unset prints info lines only; or a comma list such as `info,error`. See `logger.js`. |
| `ENABLE_LOGGING_TAG` | no | `false` | `true` adds the level (`[INFO]`, `[ERROR]`) after the timestamp. |

## Simulators

Set exactly one of these to `true`. If several are set, the first match in this table wins (the order of the checks in `index.js`). If none is set, the telematics simulator runs.

| Variable | Record key | Top-level fields (main ones for the last six) |
|---|---|---|
| `INDUSTRIAL_AUTOMATION` or `INDUSTRIAL_DATA_SIMULATOR` | `machineId` (`CNC-008`) | `timestamp`, `machineId`, `temperature`, `spindleSpeed`, `vibration`, `toolPosition`, `operationStatus` |
| `TELEMATICS_SIMULATOR` or `TELEMATICS_DATA_SIMULATOR` | `vehicleId` (`20101090`) | `vehicleId`, `timestamp`, `location`, `speed`, `rpm`, `fuelLevel`, `engineTemp`, `tirePressure`, `ignition` |
| `WEARABLE_SIMULATOR` | `deviceId` (`wearable-10002`) | `deviceId`, `timestamp`, `heartRate`, `bloodPressure`, `spo2`, `bodyTemperature`, `steps`, `sleepPhase` |
| `SOIL_SENSOR_SIMULATOR` or `SOIL_SENSOR_DATA_SIMULATOR` | `sensorId` (`soil-sensor-003`) | `sensorId`, `location`, `type`, `farmName`, `timestamp`, `moisture`, `temperature`, `pH` |
| `CREDIT_CARD_SIMULATOR` | `user_id` (`user-001`) | `transaction_id`, `user_id`, `amount`, `timestamp`, `merchant_code`, `location`, `channel`, `device_id` |
| `FLEET_TRACKING_AND_MANAGEMENT` | `asset_id` (`TRUCK_001`) | `event_type: fleet_telemetry`, speed, heading, engine, fuel, odometer, tyre pressure, `gps` |
| `VEHICLE_HEALTH_AND_PREDICTIVE_MAINTENANCE` | `asset_id` (`TRUCK_001`) | `event_type: vehicle_health`, groups `engine`, `cooling`, `intake`, `electrical`, `transmission`, `brakes`, `tyres`, `vibration`, `diagnostic_trouble_codes` |
| `GEOFENCE_EVENTS` | `asset_id` (`VAN_011`) | `event_type: vehicle_location`, `latitude`, `longitude`, speed, heading, GPS quality (`gps_accuracy_m`, `satellites_in_view`, `hdop`, `fix_type`) |
| `EV_BATTERY_DATA_SIMULATOR` | `asset_id` (`EV_041`) | `event_type: ev_battery_telemetry`, groups `battery`, `charging`, `energy`, `cooling`, `location` |
| `DRIVER_BEHAVIOR_AND_SAFETY_SIMULATOR` | `asset_id` (`TRUCK_031`) | `event_type: driver_telemetry`, pedals, steering, accelerations, `abs_active`, `seatbelt_fastened`, `driver_monitoring`, `location` |
| `LOGISTICS_DATA_SIMULATOR` | `asset_id` (`VAN_021`) | `event_type: delivery_telemetry`, job/route/shipment ids, groups `shipment`, `route`, `vehicle`, `location` |

The example keys come from one run of each simulator; the ids rotate between records. The six simulators from fleet tracking down share `schema_version: "1.0"`, `asset_id`, `asset_type`, `device_id` and an ISO 8601 `timestamp`. The first five use Unix seconds.

Sample telematics record:

```json
{"vehicleId":"20101090","timestamp":1796643125,"location":{"lat":-75.0981,"lon":83.321},"speed":44.65,"rpm":1456,"fuelLevel":52.74,"engineTemp":90,"tirePressure":{"frontLeft":31.5,"frontRight":31.02,"rearLeft":34.98,"rearRight":32.91},"ignition":"on"}
```

Telematics coordinates are random points anywhere on the globe. The fleet, geofence, EV battery, driver behaviour and logistics simulators instead move each vehicle a small step per record from a fixed start point in India (heading-based, not along real roads), so a vehicle's track is continuous. Vehicle health records carry no position.

## Add a simulator

1. Add `utils/<name>.js` that builds a record and calls `publishKafka(JSON.stringify(record), key)` from `utils/publishToKafka.js` on an interval.
2. Add an `else if (process.env.<YOUR_FLAG> === "true")` branch in `index.js`.
3. Add a row to the table above.
