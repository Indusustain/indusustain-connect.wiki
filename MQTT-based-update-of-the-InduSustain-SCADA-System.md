Here are the production-ready mosquitto_pub commands tailored to match your system's dynamic wildcard scheme (telemetry/+/data).

When published, your UI engine will extract the payload keys and render badges for units like V, A, kW, kWh, °C, %, and W/m².

1. Battery Energy Storage System (BESS / Container)
Topic: telemetry/BESS-CONTAINER-01/data
```text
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
```
2. Central Inverter / Power Conversion System (PCS)
Topic: telemetry/INVERTER-BLOCK-A/data
```text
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
```
3. String Monitoring Box (SMB / SCB)
Topic: telemetry/SMB-ARRAY-04/data
```text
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
```
4. Weather Monitoring Station (WMS)
Topic: telemetry/WMS-PLANT-01/data
```text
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
```
5. Automatic Robotic Cleaning System (ARCS) <br>
Topic: telemetry/ARCS-ROBOT-01/data <br>
```text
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
```
6. Main Plant Energy Meter (HT Metering) <br>
Topic: telemetry/HT-METER-01/data <br>
```text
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
7. Water Management System (WMS) <br>
Tracks pump operations, reservoir storage, flow rates, and water pressure. <br>
```text
$ mosquitto_pub \
  -h api.connect.indusustain.co.in \
  -p 1883 \
  -t "telemetry/WMS-PUMP-HOUSE-02/data" \
  -m '{
    "device_id": "WMS-PUMP-HOUSE-02",
    "entity_type": "WATER_MANAGEMENT",
    "inlet_flow_rate(m3/h)": 145.2,
    "outlet_flow_rate(m3/h)": 140.0,
    "reservoir_level(%)": 78.4,
    "line_pressure(bar)": 4.2,
    "pump_status": 1,
    "water_ph": 7.2,
    "turbidity(NTU)": 1.1
  }'
```
8. Sewage Treatment Plant (STP) <br>
Monitors biological treatment parameters, chemical levels, and discharge quality. <br>
```text
mosquitto_pub \
  -h api.connect.indusustain.co.in \
  -p 1883 \
  -t "telemetry/STP-PLANT-01/data" \
  -m '{
    "device_id": "STP-PLANT-01",
    "entity_type": "SEWAGE_TREATMENT",
    "influent_flow(m3/h)": 85.0,
    "dissolved_oxygen(mg/L)": 2.4,
    "ph_level": 7.5,
    "cod_level(mg/L)": 110.0,
    "bod_level(mg/L)": 28.5,
    "tss(mg/L)": 18.2,
    "aerator_status": 1,
    "sludge_level(m)": 1.65
  }'
```
9.Transmission Line Monitoring System (TLMS) <br>
Tracks high-voltage electrical parameters, conductor temperature, and ambient environmental conditions. <br>
```text
$ mosquitto_pub \
  -h api.connect.indusustain.co.in \
  -p 1883 \
  -t "telemetry/TLMS-LINE-400KV-03/data" \
  -m '{
    "device_id": "TLMS-LINE-400KV-03",
    "entity_type": "TRANSMISSION_LINE",
    "voltage_phase_a(kV)": 231.2,
    "voltage_phase_b(kV)": 230.8,
    "voltage_phase_c(kV)": 231.5,
    "line_current(A)": 620.4,
    "frequency(Hz)": 50.02,
    "conductor_temp(°C)": 48.3,
    "sag_distance(m)": 8.4,
    "power_factor": 0.96
  }'
```

10.Heavy Industrial Motor / VFD <br>
Designed for predictive maintenance (PdM) tracking vibration, temperature, load, and power. <br>
```text
mosquitto_pub \
  -h api.connect.indusustain.co.in \
  -p 1883 \
  -t "telemetry/MOTOR-CRUSHER-01/data" \
  -m '{
    "device_id": "MOTOR-CRUSHER-01",
    "entity_type": "HEAVY_MOTOR",
    "motor_speed(RPM)": 1485.0,
    "current_draw(A)": 312.4,
    "voltage_supply(V)": 415.0,
    "winding_temp(°C)": 68.2,
    "bearing_temp_de(°C)": 54.1,
    "vibration_rms(mm/s)": 2.3,
    "power_consumption(kW)": 210.8,
    "operating_hours": 12450.5,
    "motor_status": 1
  }'
```
11.Solar Inverter / PV Array <br>
Tracks generation performance, grid output, and inverter conversion efficiency. <br>
```text
mosquitto_pub \
  -h api.connect.indusustain.co.in \
  -p 1883 \
  -t "telemetry/SOLAR-INV-04/data" \
  -m '{
    "device_id": "SOLAR-INV-04",
    "entity_type": "SOLAR_INVERTER",
    "dc_input_power(kW)": 512.6,
    "ac_output_power(kW)": 498.2,
    "dc_voltage(V)": 820.0,
    "efficiency(%)": 97.19,
    "daily_energy(kWh)": 3120.5,
    "inverter_temp(°C)": 41.5,
    "grid_frequency(Hz)": 49.98,
    "inverter_status": 1
  }'
```
⛏️ Mining Industry Assets <br>
12 .Conveyor Belt System (Bulk Material Transport) <br>
Monitors high-stress bearing temperatures, belt alignment, and pull-cord safety switches to prevent catastrophic friction fires or belt tears. <br>
```text
Bash
$ mosquitto_pub \
  -h api.connect.indusustain.co.in \
  -p [1](https://oxmaint.com/industries/steel-plant/conveyor-maintenance-steel-plant)883 \
  -t "telemetry/MINING-CONVEYOR-04/data" \
  -m '{
    "device_id": "MINING-CONVEYOR-04",
    "entity_type": "OVERLAND_CONVEYOR",
    "timestamp": 1785164040,
    "bearing_temp(C)": 68.5,
    "vibration_velocity(mm/s)": 4.2,
    "belt_speed(m/s)": 3.5,
    "motor_current(A)": 145.2,
    "misalignment_fault": false,
    "pull_cord_status": 0
  }'
```
13.Jaw Crusher (Primary Ore Processing) <br>
Tracks extreme shock loads, hydraulic pressure, and structural vibration to protect the equipment from uncrushable materials (tramp iron). <br>
```text
Bash
$ mosquitto_pub \
  -h api.connect.indusustain.co.in \
  -p 1883 \
  -t "telemetry/MINING-CRUSHER-01/data" \
  -m '{
    "device_id": "MINING-CRUSHER-01",
    "entity_type": "JAW_CRUSHER",
    "timestamp": 1785164040,
    "eccentric_shaft_rpm": 220,
    "vibration_g": 3.8,
    "hydraulic_pressure(bar)": 165.0,
    "main_motor_kw": 185.5,
    "lubrication_flow(L/min)": 12.4,
    "status_code": 0
  }'
```
🔥 Thermal Power Plant Assets <br>
14.Boiler Feed Pump (Critical High-Pressure Water Delivery) <br>
Tracks cavitation risks, seal leakage, and thrust bearing wear. A failure here instantly drops a power generation unit offline.<br>
```text
Bash
$ mosquitto_pub \
  -h api.connect.indusustain.co.in \
  -p 1883 \
  -t "telemetry/TPP-BFP-02A/data" \
  -m '{
    "device_id": "TPP-BFP-02A",
    "entity_type": "BOILER_FEED_PUMP",
    "timestamp": 1785164040,
    "pump_rpm": 4200,
    "discharge_pressure(MPa)": 18.2,
    "suction_pressure(MPa)": 1.4,
    "bearing_de_temp(C)": 74.1,
    "seal_water_leakage(L/h)": 0.4,
    "vibration_axial(um)": 28.5
  }'
```
15.Induced Draft (ID) Fan (Exhaust Flue Gas System) <br>
Monitors toxic ash buildup on heavy fan blades and severe vibration imbalances that can tear the fan from its foundation.<br>
```text
Bash
$ mosquitto_pub \
  -h api.connect.indusustain.co.in \
  -p 1883 \
  -t "telemetry/TPP-IDFAN-01B/data" \
  -m '{
    "device_id": "TPP-IDFAN-01B",
    "entity_type": "INDUCED_DRAFT_FAN",
    "timestamp": 1785164040,
    "fan_speed(rpm)": 740,
    "bearing_vibration(mm/s)": 5.8,
    "motor_winding_temp(C)": 88.3,
    "inlet_draft(Pa)": -1200,
    "bearing_oil_level(%)": 92.0,
    "status_code": 0
  }'
```
🏗️ Steel Industry Assets <br>
16.Blast Furnace Cooling Stave (Smelting Infrastructure)<br>
Monitors water flow rates and temperature differences across furnace walls to prevent catastrophic molten iron breakouts.<br>
```text
Bash
$mosquitto_pub \
  -h api.connect.indusustain.co.in \
  -p 1883 \
  -t "telemetry/STEEL-BF1-STAVE12/data" \
  -m '{
    "device_id": "STEEL-BF1-STAVE12",
    "entity_type": "BF_COOLING_STAVE",
    "timestamp": 1785164040,
    "water_inlet_temp(C)": 32.5,
    "water_outlet_temp(C)": 38.1,
    "delta_temp(C)": 5.6,
    "water_flow(m3/h)": 45.2,
    "heat_flux(kW/m2)": 22.4,
    "thermocouple_body_temp(C)": 285.0
  }'
```
17.Hot Rolling Mill Stand (Steel Shaping & Compression)<br>
Measures extreme rolling forces, roll neck bearing heat, and roll speeds to ensure product gauge quality and prevent roll breakage.<br>
```text
Bash
$ mosquitto_pub \
  -h api.connect.indusustain.co.in \
  -p 1883 \
  -t "telemetry/STEEL-HSM-STAND03/data" \
  -m '{
    "device_id": "STEEL-HSM-STAND03",
    "entity_type": "ROLLING_MILL_STAND",
    "timestamp": 1785164040,
    "roll_force(kN)": 24500,
    "roll_speed(m/s)": 12.5,
    "motor_torque(Nm)": 85000,
    "drive_end_bearing_temp(C)": 62.8,
    "hydraulic_screwdown_pos(mm)": 42.15,
    "lubrication_pressure(bar)": 6.2
  }'
```
💡 Quick Tips for IoT MQTT Publishing
Consistent Schema: Stick to a consistent JSON structure across all asset types so your MQTT broker or backend pipeline can parse parameters effortlessly.<br>

Topic Naming Convention: Using telemetry/<ASSET_ID>/data keeps topic hierarchies clean for subscriptions like telemetry/+/data or telemetry/#.