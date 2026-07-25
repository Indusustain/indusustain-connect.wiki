### InduSustain Connect System Architecture
```text
┌────────────────────────────────────────────────────────────────────────┐
│                        GITHUB PAGES (Static CDN)                       │
│                                                                        │
│  connect.indusustain.co.in ──► React / SCADA Frontend (Login Page)     │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                        HTTP Requests / WebSockets
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                        AWS EC2 (InduSustain Stack)                     │
│                                                                        │
│  api.connect.indusustain.co.in  ──► Nginx Proxy                        │
│                                          │                             │
│                  ┌───────────────────────┴──────────────────────┐      │
│                  │                                              │      │
│                  ▼                                              ▼      │
│        Go API (Port 8080)                          Mosquitto (Port 9001│
│  (Auth, Queries, Control Commands)                 (Live WebSockets)   │
│                  │                                             │       │
│                  └───────────────────────┬─────────────────────┘       │
│                                          │                             │
│                                          ▼                             │
│                              TimescaleDB (Port 5432)                   │
└────────────────────────────────────────────────────────────────────────┘
```
```text
Multi-Subdomain Architecture (Common in Large Enterprise / Microservices)
Services are strictly separated by dedicated subdomains:

Frontend Dashboard: [https://connect.indusustain.co.in](https://connect.indusustain.co.in) (Hosted on GitHub Pages, Vercel, or AWS S3/CloudFront)

Go Backend API: [https://api.connect.indusustain.co.in](https://api.connect.indusustain.co.in) (Hosted on AWS EC2)

MQTT Broker: [https://mqtt.connect.indusustain.co.in](https://mqtt.connect.indusustain.co.in) (Hosted on EC2 or Managed Broker)

When Tech Companies Use This:
Decoupled Teams: Frontend developers deploy independently to Vercel/GitHub Pages via CI/CD pipelines without ever touching backend server infrastructure.

Independent Scaling: The API server and static CDN can scale, migrate, or fail independently without affecting each other.

Global CDN Offloading: Serving static React/Vue assets from global edge CDNs (Cloudflare/AWS CloudFront) reduces load on backend compute servers.
```

AWS EC2 configuration

Application and OS Images (Amazon Machine Image) <br>
Ubuntu 24.04 LTS ( HVM ) , SSD Volume type , 64-bit (x86)<br>
Storage : 20 GiB SSD type
Custom TCP port open : 1883 ( MQTT over TLS for incoming gateway data stream ) <br>
Allocated AWS EC Instance IPv4 address : 15.206.205.223 <br>
Instance Type : t2.micro <br>

```text
Architecture Flow                 
                                                                                                     Go API ( 8080 ) <-- TimescaleDB (5432)
                                                                                                          |
[ IoT Gateways / PLCs ] -->  1883 --> Mosquitto MQTT <-- (Pub/Sub) --- WebSockets (9001) <--- Nginx <--- 443 <-- Web SCADA Browser / Frontend Dashboard 
```                                                                                                           
                                                                                  
```text
📱 Tablet / HMI Browser 
(Web SCADA / Frontend) 
           │
           │  1. Rest API (HTTPS) ──►  Nginx  ──►  Go/Node API  ──►  TimescaleDB 
           │  (Historical Data)        (443)
           │
           │  2. WebSockets (WSS) ──►  Nginx  ──►  Mosquitto Broker (9001)
           └─ (Live SCADA Telemetry)    (443)
```

```text
~/indusustain-stack/
├── docker-compose.yml
├── mosquitto/
│   └── config/
│       └── mosquitto.conf
├── nginx/
│   └── conf.d/
│       └── app.conf
└── api/                <--- Right here
    ├── Dockerfile
    ├── go.mod
    ├── go.sum
    └── main.go
```
```text
Whenever you need to interact with the API or view logs going forward:</p>
Action : $ Command

View real-time API logs : $docker compose logs -f api
Check overall container status :  $docker ps
Rebuild API after code edits : $compose up -d --build api
Quick API health check : $curl -k https://localhost/api/v1/health

```
What's next ? <br>
0. Setting up the data pipeline from gateway --> server --> write to database  <br>
```text
[ LoRaWAN / Modbus ]
          │
          ▼
   ┌──────────────┐
   │ RAK Gateway  │
   └──────┬───────┘
          │ (MQTT over Port 1883)
          ▼
┌────────────────────┐      (Internal Docker Net)      ┌─────────────────────────┐
│  Mosquitto Broker  ├────────────────────────────────►│       Go API Engine     │
└────────────────────┘                                 └────────────┬────────────┘
                                                                    │ (JSONB / Hypertable)
                                                                    ▼
                                                       ┌─────────────────────────┐
                                                       │ TimescaleDB (PostgreSQL)│
                                                       └─────────────────────────┘


Component                | Status                 | Details

Ingress (Nginx)          | Online                 | Enforcing HTTPS, proxying requests to the API cleanly on /api/v1/
Broker (Mosquitto)       | Connected              | Active on ports 1883/9001, accepting incoming payloads from gateways
Backend Service          | Online                 | Connected to MQTT, listening on port 8080, handling health checks
Database Storage         | Ready                  | TimescaleDB hypertable initialized with metrics JSONB schema for EAV time-series storage


```

1.Nginx Reverse Proxy: Route public traffic ([https://api.connect.indusustain.co.in](https://api.connect.indusustain.co.in)) to the Go API or Mosquitto WebSockets (9001). <br>

2.REST Endpoints in Go: Add HTTP routes (e.g., GET /api/v1/telemetry/latest) so your frontend SCADA dashboard can fetch historical time-series data. <br>

3.Authentication: Enable MQTT username/password authentication or TLS certificates for secure hardware node publishing. <br>
