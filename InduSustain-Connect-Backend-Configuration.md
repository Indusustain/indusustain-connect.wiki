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


AWS EC2 configuration

Application and OS Images (Amazon Machine Image) <br>
Ubuntu 24.04 LTS ( HVM ) , SSD Volume type , 64-bit (x86)<br>
Storage : 20 GiB SSD type
Custom TCP port open : 1883 ( MQTT over TLS for incoming gateway data stream ) <br>
Allocated AWS EC Instance IPv4 address : 13.60.131.30 <br>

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
What's next ? <br>
0. Setting up the data pipeline from gateway --> server --> write to database  <br>
1.Nginx Reverse Proxy: Route public traffic ([https://api.connect.indusustain.co.in](https://api.connect.indusustain.co.in)) to the Go API or Mosquitto WebSockets (9001). <br>

2.REST Endpoints in Go: Add HTTP routes (e.g., GET /api/v1/telemetry/latest) so your frontend SCADA dashboard can fetch historical time-series data. <br>

3.Authentication: Enable MQTT username/password authentication or TLS certificates for secure hardware node publishing. <br>
