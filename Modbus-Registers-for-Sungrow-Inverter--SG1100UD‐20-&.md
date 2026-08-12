# Sungrow SG1100UD-20 
The Sungrow SG1100UD-20 commercial/utility-scale inverter utilizes standard Modbus RTU / Modbus TCP communication protocols for SCADA integration, typical of Sungrow’s 1500V central and modular inverter series.For seamless SCADA interfacing, Sungrow segments its database into Input Registers (Read-Only / Function Code 04) for telemetry and Holding Registers (Read/Write / Function Code 03/06/[1](https://info-support.sungrowpower.com/application/pdf/2024/04/24/DS_20240316_SG1100UD-20_Datasheet_V13_EN.pdf)6) for control parameters.

1. Critical Telemetry Parameters (Input Registers - FC 04)These data points monitor real-time inverter health and energy yield. They are structured as either 16-bit or 32-bit registers (which require reading two consecutive registers).

Register Address (Hex) | Register Address (Dec) | Parameter Name | Data Type | Scale Factor | Unit | Description / Bitmask
-- | -- | -- | -- | -- | -- | --
0x1300 | 4864 | System State | U16 | 1 | — | 0: Run, 1: Stop, 2: Key Stop, 3: Emergency Stop, 4: Standby, 5: Fault
0x1301 | 4865 | Total DC Power | U32 | 0.1 / 1 | kW | Active total PV array input power
0x1303 | 4867 | DC Voltage | U16 | 0.1 | V | Bus DC input voltage
0x1304 | 4868 | DC Current | U16 | 0.1 | A | Total current from DC inputs
0x1307 | 4871 | Total Active Power | U32 | 0.1 / 1 | kW | Real-time AC power output to the grid
0x1309 | 4873 | Reactive Power | S32 | 0.1 / 1 | kVar | Positive = Lagging, Negative = Leading
0x130B | 4875 | Power Factor | S16 | 0.001 | — | Range: -1.000 to 1.000
0x130C | 4876 | Grid Frequency | U16 | 0.01 | Hz | Target grid monitoring frequency
0x130D | 4877 | Phase A Voltage | U16 | 0.1 | V | AC Grid Side Phase A (U-phase) voltage
0x130E | 4878 | Phase B Voltage | U16 | 0.1 | V | AC Grid Side Phase B (V-phase) voltage
0x130F | 4879 | Phase C Voltage | U16 | 0.1 | V | AC Grid Side Phase C (W-phase) voltage
0x1310 | 4880 | Phase A Current | U16 | 0.1 | A | AC Grid Side Phase A current
0x1311 | 4881 | Phase B Current | U16 | 0.1 | A | AC Grid Side Phase B current
0x1312 | 4882 | Phase C Current | U16 | 0.1 | A | AC Grid Side Phase C current
0x1314 | 4884 | Daily Energy Yield | U16 | 0.1 | kWh | Resets daily at midnight
0x1315 | 4885 | Total Energy Yield | U32 | 1 | kWh | Accumulated generation lifetime
0x131D | 4893 | Internal Temperature | S16 | 0.1 | °C | Inverter internal ambient temperature

<br style="line-height:11pt"><div><span>3. Fault &amp; Alarm Codes (Input Registers) </span></div><br style="line-height:11pt"><div style="font-size:13pt;font-weight:bold;margin-bottom:11pt"><span>SCADA integration relies heavily on monitoring alarm bitmasks to flag physical trip events. </span></div><ul><li><span><span style="font-weight:bold">Register 0x1344 (4932) – Fault Word 1</span> </span></li><li><span><span style="font-weight:bold">Register 0x1345 (4933) – Fault Word 2</span> </span></li><li><span><span style="font-weight:bold">Register 0x1346 (4934) – Fault Word 3</span> </span></li></ul><div style="font-size:13pt;font-weight:bold;margin-bottom:11pt"><span><em>Common Bit Flags inside Fault Word 1:</em> </span></div><ul><li><span><span style="font-weight:bold">Bit 0</span>: Grid Overvoltage </span></li><li><span><span style="font-weight:bold">Bit 1</span>: Grid Undervoltage </span></li><li><span><span style="font-weight:bold">Bit 2</span>: Grid Overfrequency </span></li><li><span><span style="font-weight:bold">Bit 3</span>: Grid Underfrequency </span></li><li><span><span style="font-weight:bold">Bit 8</span>: Overtemperature Trip </span></li><li><span><span style="font-weight:bold">Bit 12</span>: Short Circuit Detection [<a href="https://info-support.sungrowpower.com/application/pdf/2024/04/24/DS_20240316_SG1100UD-20_Datasheet_V13_EN.pdf" data-ic="">7</a>]  </span></li></ul><div style="font-size:13pt;font-weight:bold;margin-bottom:11pt"><span>Technical SCADA Configuration Best Practices </span></div><ol><li><span><span style="font-weight:bold">Addressing Shift</span>: Check if your SCADA platform requires <span style="font-weight:bold">0-based (Relative)</span> or <span style="font-weight:bold">1-based (Absolute)</span> Modbus addressing. If your master driver uses absolute addressing, increment the decimal registers above by 1 (e.g.,  becomes ). </span></li><li><span><span style="font-weight:bold">Word Order (Endianness)</span>: For 32-bit registers (U32/S32), Sungrow defaults to <span style="font-weight:bold">Big-Endian</span> (Most Significant Word first), also noted as CDAB or AB-CD string sequences depending on your SCADA nomenclature. </span></li><li><span><span style="font-weight:bold">Hardware Connectivity</span>: Connection is directly set up using the RS485 communication terminal blocks or mapped via Ethernet interfaces embedded inside Sungrow's <span style="font-weight:bold">COM100E (Smart Communication Box)</span> or <span style="font-weight:bold">SCU1100 data loggers</span> deployed alongside the central skid. [<a href="https://www.scribd.com/document/930579903/SCU1100-UEN-Compress#:~:text=Modbus%2DTCP%20Click%E2%80%9DSystem%2D%3E%E2%80%9CTransfer%20Configuration%E2%80%9D%2D%3E%E2%80%9CModbus%E2%80%9D%2D%20forwarding%20%3E%E2%80%9DSERVER%E2%80%9D%2Csupports%20up%20to%2015%20port%20configurations." data-ic="">1</a>]  </span></li></ol><span>Would you like assistance in drafting a Python/pymodbus script to test the communications connection to these specific registers, or do you need the extended bitmask definition mapping for the Fault and Alarm registers? </span><br style="line-height:11pt"><div><div style="margin-bottom:11pt"><i>AI responses may include mistakes.</i></div></div><div data-sf="">[1]&nbsp;<a href="https://www.scribd.com/document/930579903/SCU1100-UEN-Compress#:~:text=Modbus%2DTCP%20Click%E2%80%9DSystem%2D%3E%E2%80%9CTransfer%20Configuration%E2%80%9D%2D%3E%E2%80%9CModbus%E2%80%9D%2D%20forwarding%20%3E%E2%80%9DSERVER%E2%80%9D%2Csupports%20up%20to%2015%20port%20configurations." data-ic="">https://www.scribd.com/document/930579903/SCU1100-UEN-Compress</a></div><div data-sf="">[2]&nbsp;<a href="https://info-support.sungrowpower.com/application/pdf/2024/04/24/DS_20240316_SG1100UD-20_Datasheet_V13_EN.pdf" data-ic="">https://info-support.sungrowpower.com/application/pdf/2024/04/24/DS_20240316_SG1100UD-20_Datasheet_V13_EN.pdf</a></div><div data-sf="">[3]&nbsp;<a href="https://www.scribd.com/document/535638145/Modbus-RS485-RTU-Communication-Protocol-of-PV-Grid-Connected-String-Inverters-SUNGROW#:~:text=This%20document%20describes%20the%20communication%20protocol%20for,the%20Modbus%20RTU%20protocol%20used%20for%20communica" data-ic="">https://www.scribd.com/document/535638145/Modbus-RS485-RTU-Communication-Protocol-of-PV-Grid-Connected-String-Inverters-SUNGROW</a></div><div data-sf="">[4]&nbsp;<a href="https://download.sew-eurodrive.com/download/html/31550207/en-EN/7686348299.html#:~:text=Modbus%20RTU%20The%20inverters%20support%20communication%20via,reading%20and%20the%20function%20%22Write%20Single%20Register" data-ic="">https://download.sew-eurodrive.com/download/html/31550207/en-EN/7686348299.html</a></div><div data-sf="">[5]&nbsp;<a href="https://industrialmonitordirect.com/blogs/knowledgebase/modbus-to-4-20ma-converter-rtu-to-analog-scaling-guide#:~:text=What%20is%20the%20difference%20between%20function%20codes,registers%20(read/write%20configuration)%20and%20function%2004%20r" data-ic="">https://industrialmonitordirect.com/blogs/knowledgebase/modbus-to-4-20ma-converter-rtu-to-analog-scaling-guide</a></div><div data-sf="">[6]&nbsp;<a href="https://www.seametrics.com/wp-content/uploads/GDL-SDI-12-Interface-Specs.pdf#:~:text=Each%20value%20is%2032%20bits%20in%20length%2C,read%20as%20pairs.%20Direct%20Read%20on%20AquiSta" data-ic="">https://www.seametrics.com/wp-content/uploads/GDL-SDI-12-Interface-Specs.pdf</a></div><div data-sf="">[7]&nbsp;<a href="https://info-support.sungrowpower.com/application/pdf/2024/04/24/DS_20240316_SG1100UD-20_Datasheet_V13_EN.pdf" data-ic="">https://info-support.sungrowpower.com/application/pdf/2024/04/24/DS_20240316_SG1100UD-20_Datasheet_V13_EN.pdf</a></div><div data-sf="">[8]&nbsp;<a href="https://industrialmonitordirect.com/blogs/knowledgebase/micrologix-1100-modbus-addressing-handling-6-digit-registers#:~:text=Set%20Modbus%20Offset%20to%201%20if%20the,or%200%20if%20the%20SCADA%20uses%200%2Dbased." data-ic="">https://industrialmonitordirect.com/blogs/knowledgebase/micrologix-1100-modbus-addressing-handling-6-digit-registers</a></div><br style="line-height:11pt"></span></body></html><!--EndFragment-->
</body>
</html>The Sungrow SG1100UD-20 commercial/utility-scale inverter utilizes standard Modbus RTU / Modbus TCP communication protocols for SCADA integration, typical of Sungrow’s 1500V central and modular inverter series. [[1](https://www.scribd.com/document/930579903/SCU1100-UEN-Compress#:~:text=Modbus%2DTCP%20Click%E2%80%9DSystem%2D%3E%E2%80%9CTransfer%20Configuration%E2%80%9D%2D%3E%E2%80%9CModbus%E2%80%9D%2D%20forwarding%20%3E%E2%80%9DSERVER%E2%80%9D%2Csupports%20up%20to%2015%20port%20configurations.), [2](https://info-support.sungrowpower.com/application/pdf/2024/04/24/DS_20240316_SG1100UD-20_Datasheet_V13_EN.pdf), [3](https://www.scribd.com/document/535638145/Modbus-RS485-RTU-Communication-Protocol-of-PV-Grid-Connected-String-Inverters-SUNGROW#:~:text=This%20document%20describes%20the%20communication%20protocol%20for,the%20Modbus%20RTU%20protocol%20used%20for%20communica)]  
For seamless SCADA interfacing, Sungrow segments its database into Input Registers (Read-Only / Function Code 04) for telemetry and Holding Registers (Read/Write / Function Code 03/06/16) for control parameters. [[3](https://www.scribd.com/document/535638145/Modbus-RS485-RTU-Communication-Protocol-of-PV-Grid-Connected-String-Inverters-SUNGROW#:~:text=This%20document%20describes%20the%20communication%20protocol%20for,the%20Modbus%20RTU%20protocol%20used%20for%20communica), [4](https://download.sew-eurodrive.com/download/html/31550207/en-EN/7686348299.html#:~:text=Modbus%20RTU%20The%20inverters%20support%20communication%20via,reading%20and%20the%20function%20%22Write%20Single%20Register), [5](https://industrialmonitordirect.com/blogs/knowledgebase/modbus-to-4-20ma-converter-rtu-to-analog-scaling-guide#:~:text=What%20is%20the%20difference%20between%20function%20codes,registers%20(read/write%20configuration)%20and%20function%2004%20r)]  
1. Critical Telemetry Parameters (Input Registers - FC 04) 
These data points monitor real-time inverter health and energy yield. They are structured as either 16-bit or 32-bit registers (which require reading two consecutive registers). [[6](https://www.seametrics.com/wp-content/uploads/GDL-SDI-12-Interface-Specs.pdf#:~:text=Each%20value%20is%2032%20bits%20in%20length%2C,read%20as%20pairs.%20Direct%20Read%20on%20AquiSta)]  

| Register Address (Hex) | Register Address (Dec) | Parameter Name | Data Type | Scale Factor | Unit | Description / Bitmask  |
| --- | --- | --- | --- | --- | --- | --- |
| 0x1300 | 4864 | System State | U16 | 1 | — | 0: Run, 1: Stop, 2: Key Stop, 3: Emergency Stop, 4: Standby, 5: Fault  |
| 0x1301 | 4865 | Total DC Power | U32 | 0.1 / 1 | kW | Active total PV array input power  |
| 0x1303 | 4867 | DC Voltage | U16 | 0.1 | V | Bus DC input voltage  |
| 0x1304 | 4868 | DC Current | U16 | 0.1 | A | Total current from DC inputs  |
| 0x1307 | 4871 | Total Active Power | U32 | 0.1 / 1 | kW | Real-time AC power output to the grid  |
| 0x1309 | 4873 | Reactive Power | S32 | 0.1 / 1 | kVar | Positive = Lagging, Negative = Leading  |
| 0x130B | 4875 | Power Factor | S16 | 0.001 | — | Range: -1.000 to 1.000  |
| 0x130C | 4876 | Grid Frequency | U16 | 0.01 | Hz | Target grid monitoring frequency  |
| 0x130D | 4877 | Phase A Voltage | U16 | 0.1 | V | AC Grid Side Phase A (U-phase) voltage  |
| 0x130E | 4878 | Phase B Voltage | U16 | 0.1 | V | AC Grid Side Phase B (V-phase) voltage  |
| 0x130F | 4879 | Phase C Voltage | U16 | 0.1 | V | AC Grid Side Phase C (W-phase) voltage  |
| 0x1310 | 4880 | Phase A Current | U16 | 0.1 | A | AC Grid Side Phase A current  |
| 0x1311 | 4881 | Phase B Current | U16 | 0.1 | A | AC Grid Side Phase B current  |
| 0x1312 | 4882 | Phase C Current | U16 | 0.1 | A | AC Grid Side Phase C current  |
| 0x1314 | 4884 | Daily Energy Yield | U16 | 0.1 | kWh | Resets daily at midnight  |
| 0x1315 | 4885 | Total Energy Yield | U3[2](https://info-support.sungrowpower.com/application/pdf/2024/04/24/DS_20240316_SG1100UD-20_Datasheet_V13_EN.pdf) | 1 | kWh | Accumulated generation lifetime  |
| 0x131D | 4893 | Internal Temperature | S16 | 0.1 | °C | Inverter internal ambient temperature  |

2. SCADA Control Parameters (Holding Registers - FC 03 / 06 / 16) 
These configuration maps allow your master SCADA system or Power Plant Controller (PPC) to issue active limits and remote commands. [2]  

| Register Address (Hex) | Register Address (Dec) | Command / Parameter | Data Type | Scale Factor | Unit / Range | Description  |
| --- | --- | --- | --- | --- | --- | --- |
| 0x0E00 | 3584 | Remote Start/Stop | U16 | 1 | 0x55: Start0xAA: Stop | System software power control  |
| 0x0E01 | 3585 | Active Power Regulation Mode | U16 | 1 | 0: Disallowed1: kW Limit2: % Limit | Dictates how the active power setpoint behaves  |
| 0x0E02 | 3586 | Active Power Setpoint (%) | U16 | 0.1 | 0 – 110.0 % | Percentage of rated capacity limit  |
| 0x0E03 | 3587 | Active Power Setpoint (kW) | U16 | 1 | 0 – 1100 kW | Absolute power limit regulation  |
| 0x0E04 | 3588 | Reactive Power Regulation Mode | U16 | 1 | 0: Off, 1: PF, 2: kVar | Chooses power factor or reactive control  |
| 0x0E05 | 3589 | Reactive Power Setpoint (kVar) | S16 | 1 | Var value | Dynamic plant compensation  |
| 0x0E06 | 3590 | Power Factor Setpoint | S16 | 0.001 | -0.800 to 0.800 | Dynamic grid power factor adjustments  |

3. Fault & Alarm Codes (Input Registers) 
SCADA integration relies heavily on monitoring alarm bitmasks to flag physical trip events. 

• Register 0x1344 (4932) – Fault Word 1 
• Register 0x1345 (4933) – Fault Word 2 
• Register 0x1346 (4934) – Fault Word 3 

Common Bit Flags inside Fault Word 1: 

• Bit 0: Grid Overvoltage 
• Bit 1: Grid Undervoltage 
• Bit 2: Grid Overfrequency 
• Bit 3: Grid Underfrequency 
• Bit 8: Overtemperature Trip 
• Bit 12: Short Circuit Detection [[7](https://info-support.sungrowpower.com/application/pdf/2024/04/24/DS_20240316_SG1100UD-20_Datasheet_V13_EN.pdf)]  

Technical SCADA Configuration Best Practices 

1. Addressing Shift: Check if your SCADA platform requires 0-based (Relative) or 1-based (Absolute) Modbus addressing. If your master driver uses absolute addressing, increment the decimal registers above by 1 (e.g.,  becomes ). 
2. Word Order (Endianness): For 32-bit registers (U32/S32), Sungrow defaults to Big-Endian (Most Significant Word first), also noted as CDAB or AB-CD string sequences depending on your SCADA nomenclature. 
3. Hardware Connectivity: Connection is directly set up using the RS485 communication terminal blocks or mapped via Ethernet interfaces embedded inside Sungrow's COM100E (Smart Communication Box) or SCU1100 data loggers deployed alongside the central skid. [[1](https://www.scribd.com/document/930579903/SCU1100-UEN-Compress#:~:text=Modbus%2DTCP%20Click%E2%80%9DSystem%2D%3E%E2%80%9CTransfer%20Configuration%E2%80%9D%2D%3E%E2%80%9CModbus%E2%80%9D%2D%20forwarding%20%3E%E2%80%9DSERVER%E2%80%9D%2Csupports%20up%20to%2015%20port%20configurations.)]  

Would you like assistance in drafting a Python/pymodbus script to test the communications connection to these specific registers, or do you need the extended bitmask definition mapping for the Fault and Alarm registers? 
AI responses may include mistakes.

[1] [https://www.scribd.com/document/930579903/SCU1100-UEN-Compress](https://www.scribd.com/document/930579903/SCU1100-UEN-Compress#:~:text=Modbus%2DTCP%20Click%E2%80%9DSystem%2D%3E%E2%80%9CTransfer%20Configuration%E2%80%9D%2D%3E%E2%80%9CModbus%E2%80%9D%2D%20forwarding%20%3E%E2%80%9DSERVER%E2%80%9D%2Csupports%20up%20to%2015%20port%20configurations.)
[2] https://info-support.sungrowpower.com/application/pdf/2024/04/24/DS_20240316_SG1100UD-20_Datasheet_V13_EN.pdf
[3] [https://www.scribd.com/document/535638145/Modbus-RS485-RTU-Communication-Protocol-of-PV-Grid-Connected-String-Inverters-SUNGROW](https://www.scribd.com/document/535638145/Modbus-RS485-RTU-Communication-Protocol-of-PV-Grid-Connected-String-Inverters-SUNGROW#:~:text=This%20document%20describes%20the%20communication%20protocol%20for,the%20Modbus%20RTU%20protocol%20used%20for%20communica)
[4] [https://download.sew-eurodrive.com/download/html/31550207/en-EN/7686348299.html](https://download.sew-eurodrive.com/download/html/31550207/en-EN/7686348299.html#:~:text=Modbus%20RTU%20The%20inverters%20support%20communication%20via,reading%20and%20the%20function%20%22Write%20Single%20Register)
[5] [https://industrialmonitordirect.com/blogs/knowledgebase/modbus-to-4-20ma-converter-rtu-to-analog-scaling-guide](https://industrialmonitordirect.com/blogs/knowledgebase/modbus-to-4-20ma-converter-rtu-to-analog-scaling-guide#:~:text=What%20is%20the%20difference%20between%20function%20codes,registers%20(read/write%20configuration)%20and%20function%2004%20r)
[6] [https://www.seametrics.com/wp-content/uploads/GDL-SDI-12-Interface-Specs.pdf](https://www.seametrics.com/wp-content/uploads/GDL-SDI-12-Interface-Specs.pdf#:~:text=Each%20value%20is%2032%20bits%20in%20length%2C,read%20as%20pairs.%20Direct%20Read%20on%20AquiSta)
[7] https://info-support.sungrowpower.com/application/pdf/2024/04/24/DS_20240316_SG1100UD-20_Datasheet_V13_EN.pdf
[8] [https://industrialmonitordirect.com/blogs/knowledgebase/micrologix-1100-modbus-addressing-handling-6-digit-registers](https://industrialmonitordirect.com/blogs/knowledgebase/micrologix-1100-modbus-addressing-handling-6-digit-registers#:~:text=Set%20Modbus%20Offset%20to%201%20if%20the,or%200%20if%20the%20SCADA%20uses%200%2Dbased.)

