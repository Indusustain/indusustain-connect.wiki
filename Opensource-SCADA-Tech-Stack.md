```text
Function                | Open-source Tech Stack             | Role & Complementary Integration

1. Modbus Engine        | Telegraf or Go-Modbus / NModbus    | Polling field assets over Modbus and forwarding normalized JSON payloads to Kafka.
2. Message Broker       | Apache Kafka / Eclipse Mosquitto   | Acts as the real-time buffer between field edge devices, SCADA UI, and Apache Spark.
3. Real-time HMI        | FSHMI / Web-based Canvas / Grafana | Rendering plant single-line diagrams (SLD), alarm logs, and real-time control dials.
4. Data Engine          | Apache Spark (PySpark / Scala)     | Continuous processing, batch transformations, degradation ML models, and aggregations.a
5. Time Series Database | TimescaleDB (PostgreSQL extension) | Long-term high-throughput storage for processed metrics and raw telemetry.
```
This open-source tech stack can scale from a tiny 1 kW micro-plant all the way up to multi-Gigawatt (10+ GW) portfolio-level scale.<br>

However, the architecture design determines its limits. Running all these services on a single server will hit a bottleneck around 200 MW to 500 MW. Distributing them across a clustered cloud/edge environment removes those limits, allowing the stack to scale infinitely.<br>

The Scale Capability Breakdown <br>
* To understand how high this stack can scale, let's break down what a 1 GW (1,000 MW) Solar Plant looks like in raw telemetry volume:<br>
* Physical Assets: ~100 Inverter Control Rooms (ICRs), ~400 Central Inverters (or ~4,000 String Inverters), ~20,000 String Monitoring Boxes (SMBs), and Weather Stations (WMS).<br>
* Total Data Points (Tags): ~250,000 to 500,000 parameters (voltage, current, power, status bits, irradiance, temperatures).<br>
* Ingestion Rate: Polled every 1 second = 250,000 to 500,000 writes per second.<br>

```text
Here is how each layer in your stack handles that load:

Technology Layer                         | Single Server Limits(Vertical Scale)| Clustered Limits (Horizontal Scale)          | Maximum Power Capacity

Ingestion Engine (Telegraf / Go-Modbus)  | ~50,000 tags/sec                    | Unlimited (1 Telegraf container per Inverter Block/ICR)    | 10+ GW
Message Broker (Kafka / Mosquitto)       | ~100,000 msgs/sec (Mosquitto)       | >2,000,000 msgs/sec (Kafka Cluster)                        | 10+ GW
Computation & Analytics (Apache Spark)   | ~4 cores / 16GB RAM                 | Unlimited Nodes (Spark on Kubernetes / YARN)               | 10+ GW
Time-Series DB (TimescaleDB)             | ~100,000 to 200,000 writes/sec      | >1,000,000 writes/sec (Timescale Distributed / Multi-Node) |2 GW – 5 GW
HMI & Visualization (Grafana/Web Canvas) | ~50 Concurrent Users                | Load-Balanced Grafana + Redis Cache                        | 10+ GW
```
Scale Boundaries & Architectural Thresholds <br>
[ Tier 1: 1 kW – 10 MW ] ──► Single Edge Device (Raspberry Pi / Industrial PC)  <br>
[ Tier 2: 10 MW – 200 MW ] ──► Single Heavy On-Prem Server (64-core, 128GB RAM)  <br>
[ Tier 3: 200 MW – 1 GW ] ──► Distributed Edge (ICRs) + Clustered DB & Kafka  <br>
[ Tier 4: 1 GW – 10 GW+ ] ──► Multi-Region Kafka + Apache Spark Cluster + Data Lakehouse (Iceberg)  <br>

Tier 1: Micro to Medium (1 kW to 10 MW)
* Setup: Docker Compose running on a single Mini-PC, Edge Gateway, or Raspberry Pi.
* Component Roles: Telegraf polls Modbus directly $\rightarrow$ Mosquitto MQTT $\rightarrow$ Lightweight Python script for PR $\rightarrow$ Single TimescaleDB instance $\rightarrow$ Grafana.
* Bottleneck: None. Hardware resource usage stays under 15 CPU% and 2GB RAM.

Tier 2: Utility Block (10 MW to 200 MW)
* Setup: Single high-spec bare-metal server in the Main Control Room (MCR) (e.g., 32 Cores, 64GB RAM, NVMe SSDs).
* Component Roles: Multiple Telegraf instances poll field ICRs over Modbus TCP $\rightarrow$ Apache Kafka or Mosquitto $\rightarrow$ Local PySpark job processes 1-minute aggregations $\rightarrow$ TimescaleDB.
* Bottleneck: Disk I/O on TimescaleDB if continuous aggregates and hypertable 

Tier 3: Large Utility Scale (200 MW to 1 GW)
* Setup: Distributed Architecture. <br>
Component Roles:
* Edge: Lightweight Telegraf or Go-Modbus microservices run locally on edge hardware inside every Inverter Control Room (ICR) to handle local polling.
* Bus: Edge collectors publish data over the plant fiber network to a 3-node Apache Kafka cluster.
* Analytics: Apache Spark streams from Kafka in real-time, performing PR calculations and anomaly detection in memory before writing to storage.
* Database: TimescaleDB handles the raw ingestion stream (~300k metrics/sec) using parallel worker threads, native hypertable partitioning, and automatic 90% columnar compression.

Tier 4: GW-Scale to Multi-GW Portfolio (1 GW to 10+ GW)
* The DB Shift: A single PostgreSQL/TimescaleDB node will eventually saturate CPU/RAM at around 1 Million to 2 Million metrics/sec (roughly 3 GW to 5 GW of 1-second telemetry).
* The Solution:
* Keep TimescaleDB for "Hot Data" (last 30–90 days) for real-time SCADA screens and Grafana dashboards.
* Use Apache Spark to dump long-term "Cold Data" into open-source columnar data lakes like Apache Iceberg / Parquet on MinIO (S3).
* This setup allows querying 10+ years of historical data across hundreds of solar sites using Spark SQL without slowing down live SCADA screens.

# Strategic Tuning Recommendations for GW-Scale <br>
To reach GW-scale with this specific stack, apply these optimizations:<br>
1.Use Sparkplug B with MQTT or Kafka Protobuf: Avoid raw JSON payloads from Telegraf. Serializing Modbus logs into Protobuf or Sparkplug B reduces network bandwidth and CPU parsing overhead by over 70%. <br>
2.Batch Writes to TimescaleDB: Never execute single INSERT statements. Ensure Apache Spark or Telegraf writes to TimescaleDB in micro-batches (e.g., 5,000 to 10,000 rows per transaction). <br>
3.Timescale Compression Policies: Turn on TimescaleDB's native columnar compression for chunks older than 12 hours. This cuts disk usage by 90% and speeds up analytical queries on historical data by orders of magnitude. <br>

# Step-by-Step Component Interactions
1. Inverters / SMBs <-> Telegraf / Go-Modbus
* Interaction Type: Active Polling via Modbus TCP / RS-485 Modbus RTU.
* Data Transferred: Raw register values (Holding Registers, Input Registers: DC Current, AC Voltage, Frequency, Irradiance).
* How it interacts: Telegraf/Go-Modbus acts as a master client issuing read commands every 100ms–1000ms.
2. Telegraf / Go-Modbus -> Apache Kafka / Eclipse Mosquitto
* Interaction Type: Producer / Publisher over TCP/IP.
* Data Transferred: Serialized JSON, Protobuf, or Sparkplug B messages.
* How it interacts: Telegraf formats the raw Modbus register data into a structured payload (e.g., {"inverter_id": "INV_01", "active_power_kw": 1250.5, "timestamp": 1721990000}) and pushes it to Kafka topics like solar/site1/inverters.
3. Apache Kafka / Mosquitto -> Apache Spark (PySpark)
* Interaction Type: Distributed Stream Subscription (Kafka Spark Streaming Connector).
* Data Transferred: Continuous micro-batch streams of raw telemetry.
* How it interacts: PySpark acts as a Kafka Consumer group. It pulls real-time messages from Kafka topics into memory, executes mathematical models (Performance Ratio $PR$, string variance check, thermal degradation), and creates structured streaming dataframes.
4. Apache Spark (PySpark) ->  TimescaleDB
* Interaction Type: High-throughput batch writes over PostgreSQL JDBC Driver.
* Data Transferred: Transformed time-series metrics, computed PR, anomaly flags, and hourly/daily aggregations.
* How it interacts: Spark writes directly into TimescaleDB Hypertables using bulk transactions (spark.write.format("jdbc")), minimizing write overhead on PostgreSQL.
5. TimescaleDB <-> Grafana / FSHMI / Web Canvas
* Interaction Type: SQL Query & Response over PostgreSQL Data Source Connection.
* Data Transferred: Historical trends, alarm logs, plant overview summaries, and real-time state metrics.
* How it interacts: Grafana panels periodically run SQL queries (e.g., SELECT time, avg(instantaneous_pr) FROM realtime_pr_metrics WHERE time > NOW() - INTERVAL '1 hour') to render line charts, single-line diagrams (SLD), and alarm lists.
6. Apache Kafka ->  Grafana (Low-Latency Streaming Bypass)
* Interaction Type: Live Streaming via Grafana Kafka Datasource Plugin / WebSockets.
* Data Transferred: Sub-second live active power and status bits.
* How it interacts: Bypasses database queries entirely for real-time SCADA single-line diagram (SLD) screens. Grafana subscribes directly to Kafka topics to render flickering breaker states or live digital meter dials instantaneously.
7. Grafana -> Telegraf -> Field Devices (Reverse Control Path)
* Interaction Type: Operational Command Dispatch.
* Data Transferred: Control commands (e.g., Trip Circuit Breaker, Curtail Active Power to 80%).
* How it interacts: An operator clicks an action button on the Grafana HMI. Grafana triggers an HTTP REST webhook to an API service wrapping Go-Modbus / Telegraf. The service writes the target value directly to the Modbus Holding Register on the field PLC/Inverter.


