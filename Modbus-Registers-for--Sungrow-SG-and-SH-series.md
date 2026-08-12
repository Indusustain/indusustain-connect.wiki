To map your monitoring or home automation system, you need the Sungrow Modbus Communication Protocol. Sungrow relies on a standardized register layout across most of its PV string inverters (such as the SG and SH series) using Modbus RTU via RS485 or Modbus TCP via Ethernet.

# 🛠️ Core Communication Settings
* Default Baud Rate: 9600 bps
* Data/Stop/Parity Bits: 8 data bits, [1](https://gist.github.com/janispritzkau/277f94f28421e60308c9f99a736621fa) stop bit, No parity
* Default Slave / Unit ID: Usually 1 for direct connections, or [2](https://www.scribd.com/document/535638145/Modbus-RS485-RTU-Communication-Protocol-of-PV-Grid-Connected-String-Inverters-SUNGROW)47 when communicating through a Sungrow Logger 1000.
* Port (Modbus TCP): [5](https://powernsun.com/sungrow-125cx-p2-string-inverter/?srsltid=AfmBOoqWcaq7skITsmsvjxsB-QA3BSyNrBLT2ZYeRKnefSHvhzO5ErhQ)02
* Note on Offsets: Depending on your Modbus polling client (e.g., Home Assistant, Modbus Poll), you may need to subtract 1 from the addresses listed below.


📊 Common Read-Only Input Registers (Function Code 04)These registers provide the real-time operational metrics of your string inverter

Parameter Name | Register Address | Data Type | Scale Factor / Unit | Description
-- | -- | -- | -- | --
System State | 5000 / 3843 | U16 | 1 | Operating state code (e.g., Run, Stop, Fault)
Nominal Power | 5001 | U16 | 0.1 kW | Rated power output capacity of the inverter
Total Active Power | 5031 / 13007 | U32 | 1 W or 0.001 kW | Combined active AC power output
Daily Energy | 5003 / 13001 | U16 | 0.1 kWh | Energy generated today
Total Energy | 5004 / 13002 | U32 | 1 kWh | Total cumulative energy generated
Internal Temp | 5008 / 13022 | S16 | 0.1 °C | Internal temperature of the inverter
MPPT 1 Voltage | 5011 | U16 | 0.1 V | DC Input voltage for tracker 1
MPPT 1 Current | 5012 | U16 | 0.1 A | DC Input current for tracker 1
MPPT 2 Voltage | 5013 | U16 | 0.1 V | DC Input voltage for tracker 2
MPPT 2 Current | 5014 | U16 | 0.1 A | DC Input current for tracker 2
Phase A Voltage | 5019 / 13012 | U16 | 0.1 V | Grid Phase A/L1 Voltage
Phase B Voltage | 5020 / 13013 | U16 | 0.1 V | Grid Phase B/L2 Voltage
Phase C Voltage | 5021 / 13014 | U16 | 0.1 V | Grid Phase C/L3 Voltage
Grid Frequency | 5036 / 13011 | U16 | 0.1 Hz | Utility grid frequency

🛠️ Core Communication Settings 

• Default Baud Rate: 9600 bps 
• Data/Stop/Parity Bits: 8 data bits, 1 stop bit, No parity 
• Default Slave / Unit ID: Usually 1 for direct connections, or 247  when communicating through a Sungrow Logger 1000 . 
• Port (Modbus TCP): 502 
• Note on Offsets: Depending on your Modbus polling client (e.g., Home Assistant, Modbus Poll), you may need to subtract 1 from the addresses listed below. [[1](https://www.scribd.com/document/535638145/Modbus-RS485-RTU-Communication-Protocol-of-PV-Grid-Connected-String-Inverters-SUNGROW#:~:text=Valid%20for%20device%20types:%20*%20Introduction.%20This,to%20the%20communication%20between%20Sungrow%20PV.%20grid), [6](https://community.homey.app/t/modbus-register-logger-1000-sungrow/126405#:~:text=PirateEnthusiast%20February%205%2C%202025%2C%208:24am%202%20Hello%2C,is%20correct%2C%20however%20missing%20some%20critical%20detai), [7](https://www.youtube.com/watch?v=9_Z7WYhRmEA#:~:text=hi%20everyone%20welcome%20back%20to%20the%20channel,Sunrow%20logger%20and%20test%20it%20using%20Mo), [8](https://www.scribd.com/document/660188837/Modbus-Protocol-Specification-for-Prometer-100#:~:text=the%20RTU%20mode%20of%20transmission%2C%20with%208,bits%2C%20no%20parity%2C%20and%20one%20stop%20bit.), [9](https://arxivar.ascontecnologic.com/Default.aspx?doctype=MAN.INSTALLA&Testo179_1=P_K-1-3series_E_--#:~:text=The%20byte%20format%20is%20fixed:%208%20bits,controllers%20using%20the%20MODBUS%20protocol%20in%20t)]  

📊 Common Read-Only Input Registers (Function Code 04) 
These registers provide the real-time operational metrics of your string inverter. [[1](https://www.scribd.com/document/535638145/Modbus-RS485-RTU-Communication-Protocol-of-PV-Grid-Connected-String-Inverters-SUNGROW#:~:text=Valid%20for%20device%20types:%20*%20Introduction.%20This,to%20the%20communication%20between%20Sungrow%20PV.%20grid)]  

| Parameter Name | Register Address | Data Type | Scale Factor / Unit | Description  |
| --- | --- | --- | --- | --- |
| System State | 5000 / 3843 | U16 | 1 | Operating state code (e.g., Run, Stop, Fault)  |
| Nominal Power | 5001 | U16 | 0.1 kW | Rated power output capacity of the inverter  |
| Total Active Power | 5031 / 13007 | U32 | 1 W or 0.001 kW | Combined active AC power output  |
| Daily Energy | 5003 / 13001 | U16 | 0.1 kWh | Energy generated today  |
| Total Energy | 5004 / 13002 | U32 | 1 kWh | Total cumulative energy generated  |
| Internal Temp | 5008 / 13022 | S16 | 0.1 °C | Internal temperature of the inverter  |
| MPPT 1 Voltage | 5011 | U16 | 0.1 V | DC Input voltage for tracker 1  |
| MPPT 1 Current | 5012 | U16 | 0.1 A | DC Input current for tracker 1  |
| MPPT 2 Voltage | 5013 | U16 | 0.1 V | DC Input voltage for tracker 2  |
| MPPT 2 Current | 5014 | U16 | 0.1 A | DC Input current for tracker 2  |
| Phase A Voltage | 5019 / 13012 | U16 | 0.1 V | Grid Phase A/L1 Voltage  |
| Phase B Voltage | 5020 / 13013 | U16 | 0.1 V | Grid Phase B/L2 Voltage  |
| Phase C Voltage | 5021 / 13014 | U16 | 0.1 V | Grid Phase C/L3 Voltage  |
| Grid Frequency | 5036 / 13011 | U16 | 0.1 Hz | Utility grid frequency  |

⚙️ Common Holding Registers (Function Codes 03 / 06 / 16) 
These registers are used to view and write control configurations. [[10](https://www.sevensensor.com/input-registers-vs-holding-registers-in-pv-sensors-what-solar-engineers-really-need-to-know#:~:text=What%20Are%20Modbus%20Registers?%20Input%20Registers%20(Function,Registers%20(Function%20Code%2003):%20read/write%2C%20used%20fo)]  

| Parameter Name | Register Address | Data Type | Scale Factor | Range / Values  |
| --- | --- | --- | --- | --- |
| Power Limitation | 10002 | U16 | 0.1 % | 0 – 1000 (0% to 100% output cap)  |
| Active Power Switch | 10001 | U16 | 1 | 0xAA (Start), 0x55 (Stop)  |
| Power Factor Cmd | 10006 | U16 | 0.001 | 800 – 1000 (0.800 to 1.000)  |
| Reactive Power Cmd | 10007 | S16 | 0.1 % | -1000 – 1000 (-100% to 100%)  |

🔋 Hybrid-Specific Input Registers (SH5.0RT / SH10RT Series) 
If you are using a hybrid string inverter with battery storage, use these additional map allocations: [[2](https://gist.github.com/janispritzkau/277f94f28421e60308c9f99a736621fa), [11](https://info-support.sungrowpower.com/application/pdf/2022/11/14/SH5.0_6.0_8.0_10RT-UEN-Ver19-202210.pdf)]  

| Parameter Name | Register Address | Data Type | Scale Factor / Unit | Description  |
| --- | --- | --- | --- | --- |
| Battery SOC | 13023 | U16 | 0.1 % | State of Charge (Remaining battery)  |
| Battery SOH | 13024 | U16 | 0.1 % | State of Health of the battery cells  |
| Battery Power | 13021 | U32 | 1 W | Charge (positive) / Discharge (negative)  |
| Load Power | 13008 | U32 | 1 W | Real-time home consumption  |
| Export Power | 13009 | S32 | 1 W | Power feeding to grid (+) or buying (-)  |

To ensure the correct schema mapping, could you share the exact model number of your Sungrow inverter (e.g., SG10RT, SG110CX, or SH10RT) and the software platform you are using for integration? 
AI responses may include mistakes.

[1] [https://www.scribd.com/document/535638145/Modbus-RS485-RTU-Communication-Protocol-of-PV-Grid-Connected-String-Inverters-SUNGROW](https://www.scribd.com/document/535638145/Modbus-RS485-RTU-Communication-Protocol-of-PV-Grid-Connected-String-Inverters-SUNGROW#:~:text=Valid%20for%20device%20types:%20*%20Introduction.%20This,to%20the%20communication%20between%20Sungrow%20PV.%20grid)
[2] https://gist.github.com/janispritzkau/277f94f28421e60308c9f99a736621fa
[3] https://info-support.sungrowpower.com/application/pdf/2022/09/09/SG3.0-20RT-UEN-Ver17-202208-%E6%BE%B3%E6%B4%B2.pdf
[4] [https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant/blob/main/README.md](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant/blob/main/README.md#:~:text=The%20Modbus%20register%20mapping%20is%20based%20on,documents%20are%20available%20from%20Sungrow%20support.%20They)
[5] [https://powernsun.com/sungrow-125cx-p2-string-inverter/](https://powernsun.com/sungrow-125cx-p2-string-inverter/#:~:text=With%20a%20distinct%20emphasis%20on%20catering%20to,industry%2Dleading%20PV%20inverters%2C%20Sungrow%20(%20Sungrow%20&)
[6] [https://community.homey.app/t/modbus-register-logger-1000-sungrow/126405](https://community.homey.app/t/modbus-register-logger-1000-sungrow/126405#:~:text=PirateEnthusiast%20February%205%2C%202025%2C%208:24am%202%20Hello%2C,is%20correct%2C%20however%20missing%20some%20critical%20detai)
[7] [https://www.youtube.com/watch?v=9_Z7WYhRmEA](https://www.youtube.com/watch?v=9_Z7WYhRmEA#:~:text=hi%20everyone%20welcome%20back%20to%20the%20channel,Sunrow%20logger%20and%20test%20it%20using%20Mo)
[8] [https://www.scribd.com/document/660188837/Modbus-Protocol-Specification-for-Prometer-100](https://www.scribd.com/document/660188837/Modbus-Protocol-Specification-for-Prometer-100#:~:text=the%20RTU%20mode%20of%20transmission%2C%20with%208,bits%2C%20no%20parity%2C%20and%20one%20stop%20bit.)
[9] [https://arxivar.ascontecnologic.com/Default.aspx?doctype=MAN.INSTALLA&Testo179_1=P_K-1-3series_E_--](https://arxivar.ascontecnologic.com/Default.aspx?doctype=MAN.INSTALLA&Testo179_1=P_K-1-3series_E_--#:~:text=The%20byte%20format%20is%20fixed:%208%20bits,controllers%20using%20the%20MODBUS%20protocol%20in%20t)
[10] [https://www.sevensensor.com/input-registers-vs-holding-registers-in-pv-sensors-what-solar-engineers-really-need-to-know](https://www.sevensensor.com/input-registers-vs-holding-registers-in-pv-sensors-what-solar-engineers-really-need-to-know#:~:text=What%20Are%20Modbus%20Registers?%20Input%20Registers%20(Function,Registers%20(Function%20Code%2003):%20read/write%2C%20used%20fo)
[11] https://info-support.sungrowpower.com/application/pdf/2022/11/14/SH5.0_6.0_8.0_10RT-UEN-Ver19-202210.pdf