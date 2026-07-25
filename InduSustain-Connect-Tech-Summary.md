System Summary & Reference Guide
1. Database & Infrastructure Credentials
```text
Component                 | Setting / Parameter |                Active Value

Database Name             | DB_NAME / PostgreSQL Database       | scada_db
Database User             | POSTGRES_USER / DB_USER             | admin
Database Container        | Container Name                      | indusustain_db (Service: timescaledb)
Telemetry Table           | TimescaleDB Hypertable              | device_telemetry
MQTT Broker Host          | Docker Internal Service Name        | mosquitto
Native MQTT Port          | Edge devices & field gateways       | 1883
WebSockets Port           | Web UI & browser connections        | 9001
Go API Port               | HTTP Internal REST Container        | 8080
Public Domain             | HTTPS SSL / Nginx Gateway           | api.connect.indusustain.co.in
Secure WebSocket Endpoint | Public Dashboard WSS URL            | wss://api.connect.indusustain.co.in/mqtt
```
2. Telemetry Ingestion Workflow
```text
[ Edge Hardware / Gateway ] 
       │ 
       ▼ (Publishes JSON over MQTT:1883 to topic "telemetry/{device_id}/data")
[ Mosquitto Broker ] (indusustain_mqtt)
       │
       ├───────────────────────────────────────────┐
       ▼ (Internal MQTT Sub on port 1883)          ▼ (Proxied WSS over port 9001)
[ Go API Service ] (indusustain_api)         [ Nginx Reverse Proxy ]
       │ (JSON Unmarshal & SQL Insert)             │ (TLS Encryption)
       ▼                                           ▼
[ TimescaleDB: scada_db ]                    [ Frontend SCADA Dashboard ]
 (Table: device_telemetry)                    (wss://api.connect.indusustain.co.in/mqtt)
```
1.Publishing (Field Devices): Edge devices (RP2040, LoRaWAN gateways, ARCS field controllers) send JSON payloads to the topic structure expected by the Go subscriber
Topic Pattern: telemetry/{device_id}/data <br>
Example Payload:<br>
```text
JSON
{
  "device_id": "arcs-robot-01",
  "battery_voltage": 24.5,
  "brush_rpm": 1500,
  "status_code": 0
}
```
2.Ingestion (Go Service): The Go service (indusustain_api) listens on telemetry/+/data, unmarshals the payload, extracts the metric fields, and logs:<br>
```text
SQL
INSERT INTO device_telemetry (time, device_id, status_code, metrics, raw_payload)
VALUES (NOW(), 'arcs-robot-01', 0, '{"battery_voltage": 24.5, "brush_rpm": 1500}', '...');
```

3.Public Exposure (Nginx Reverse Proxy):
```text
REST Calls: https://api.connect.indusustain.co.in/ --> http://api:8080/
WebSockets: wss://api.connect.indusustain.co.in/mqtt --> http://mosquitto:9001
```
4.Operational Command Cheat Sheet <br>
Verify Telemetry Data in TimescaleDB: <br>
```text
Bash
$ docker exec -it indusustain_db psql -U admin -d scada_db -c "SELECT time, device_id, status_code, metrics FROM device_telemetry ORDER BY time DESC LIMIT 5;"
```
Publish Test Telemetry Frame:<br>
```text
Bash
$ docker exec -it indusustain_mqtt mosquitto_pub \
  -t "telemetry/arcs-robot-01/data" \
  -m '{"device_id":"arcs-robot-01","battery_voltage":24.5,"brush_rpm":1500,"status_code":0}'
```
Test Secure WebSocket Connection:<br>
```text
Bash
$ npx wscat -c wss://api.connect.indusustain.co.in/mqtt -s mqtt
```
Test Public REST Health Endpoint:
```text
$ curl -i https://api.connect.indusustain.co.in/api/v1/health
```