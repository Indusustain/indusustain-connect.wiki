```text
Here are the production-ready mosquitto_pub commands tailored to match your system's dynamic wildcard scheme (telemetry/+/data).

When published, your UI engine will extract the payload keys and render badges for units like V, A, kW, kWh, °C, %, and W/m².

1. Battery Energy Storage System (BESS / Container)
Topic: telemetry/BESS-CONTAINER-01/data

Bash
$ mosquitto_pub \
  -h api.connect.indusustain.co.in \
  -p 1883 \
  -t "telemetry/BESS-CONTAINER-01/data" \
  -m '{
    "device_id": "BESS-CONTAINER-01",
    "entity_type": "BESS",
    "soc(%)": 84.5,
    "soh(%)": 98.2,
    "battery_voltage(V)": 752.4,
    "charge_current(A)": 120.5,
    "rack_temp(°C)": 26.8,
    "active_power(kW)": 90.6,
    "system_status": 1
  }'
2. Central Inverter / Power Conversion System (PCS)
Topic: telemetry/INVERTER-BLOCK-A/data

Bash
$ mosquitto_pub \
  -h api.connect.indusustain.co.in \
  -p 1883 \
  -t "telemetry/INVERTER-BLOCK-A/data" \
  -m '{
    "device_id": "INVERTER-BLOCK-A",
    "entity_type": "CENTRAL_INVERTER",
    "dc_voltage(V)": 1100.2,
    "dc_current(A)": 450.0,
    "ac_power(kW)": 490.5,
    "grid_frequency(Hz)": 50.01,
    "efficiency(%)": 98.6,
    "temperature(°C)": 42.1
  }'
3. String Monitoring Box (SMB / SCB)
Topic: telemetry/SMB-ARRAY-04/data

Bash
$ mosquitto_pub \
  -h api.connect.indusustain.co.in \
  -p 1883 \
  -t "telemetry/SMB-ARRAY-04/data" \
  -m '{
    "device_id": "SMB-ARRAY-04",
    "entity_type": "STRING_COMBINER_BOX",
    "bus_voltage(V)": 1080.5,
    "total_current(A)": 185.2,
    "string_1_current(A)": 9.2,
    "string_2_current(A)": 9.1,
    "internal_temp(°C)": 38.4,
    "spd_status": 1
  }'
4. Weather Monitoring Station (WMS)
Topic: telemetry/WMS-PLANT-01/data

Bash
$ mosquitto_pub \
  -h api.connect.indusustain.co.in \
  -p 1883 \
  -t "telemetry/WMS-PLANT-01/data" \
  -m '{
    "device_id": "WMS-PLANT-01",
    "entity_type": "WEATHER_STATION",
    "ghi_irradiance(W/m²)": 890.5,
    "poa_irradiance(W/m²)": 945.2,
    "module_temp(°C)": 48.6,
    "ambient_temp(°C)": 33.2,
    "wind_speed(m/s)": 4.1,
    "humidity(%)": 42.0
  }'
5. Automatic Robotic Cleaning System (ARCS)
Topic: telemetry/ARCS-ROBOT-01/data

Bash
$ mosquitto_pub \
  -h api.connect.indusustain.co.in \
  -p 1883 \
  -t "telemetry/ARCS-ROBOT-01/data" \
  -m '{
    "device_id": "ARCS-ROBOT-01",
    "entity_type": "SOLAR_CLEANING_ROBOT",
    "battery_voltage(V)": 25.6,
    "brush_rpm": 1450,
    "motor_current(A)": 3.2,
    "travel_speed(m/s)": 0.35,
    "status_code": 0
  }'
6. Main Plant Energy Meter (HT Metering)
Topic: telemetry/HT-METER-01/data

Bash
$ mosquitto_pub \
  -h api.connect.indusustain.co.in \
  -p 1883 \
  -t "telemetry/HT-METER-01/data" \
  -m '{
    "device_id": "HT-METER-01",
    "entity_type": "ENERGY_METER",
    "active_power(kW)": 4850.0,
    "reactive_power(kVAR)": 120.0,
    "export_energy(kWh)": 24580.5,
    "power_factor": 0.99,
    "frequency(Hz)": 50.02
  }'
```