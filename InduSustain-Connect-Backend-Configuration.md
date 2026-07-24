AWS EC2 configuration

Application and OS Images (Amazon Machine Image) <br>
Ubuntu 24.04 LTS ( HVM ) , SSD Volume type , 64-bit (x86)<br>
Storage : 20 GiB SSD type
Custom TCP port open : 1883 ( MQTT over TLS for incoming gateway data stream ) <br>
Allocated AWS EC Instance IPv4 address : 13.60.131.30 <br>

Architecture Flow <br>
                            
                                                                                                     Go API ( 8080 ) <-- TimescaleDB (5432)
                                                                                                          |
[ IoT Gateways / PLCs ] -->  1883 --> Mosquitto MQTT <-- (Pub/Sub) --- WebSockets (9001) <--- Nginx <--- 443 <-- Web SCADA Browser / Frontend Dashboard <br><br>
                                                                                                       
       
                                                                                  
     
📱 Tablet / HMI Browser <br>
(Web SCADA / Frontend) <br>
           │<br>
           │  1. Rest API (HTTPS) ──►  Nginx  ──►  Go/Node API  ──►  TimescaleDB <br>
           │  (Historical Data)         (443)<br>
           │<br>
           │  2. WebSockets (WSS) ──►  Nginx  ──►  Mosquitto Broker (9001)<br>
           └─ (Live SCADA Telemetry)    (443)<br>


