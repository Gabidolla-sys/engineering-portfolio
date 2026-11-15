# SCADA Data Integration & Monitoring Test Bench

**Category:** Industrial Automation / SCADA / IIoT

> Software-based SCADA integration prototype developed and tested using a virtual PLC simulator. Physical sensors and industrial PLC hardware were not used.

## Overview

A practical learning project prepared for a SCADA Engineer technical assignment at Otan Limited. The test bench connects a Python-based virtual process simulator to IGSS V18 over Modbus TCP, then forwards process data through the IGSS MQTT Gateway and Mosquitto to Node-RED for JSON normalization and monitoring.

## System Architecture

![SCADA test bench architecture](docs/images/scada-architecture.png)

Data path: **Python virtual PLC → Modbus TCP → IGSS V18 → IGSS MQTT Gateway → Mosquitto MQTT → Node-RED**. A separate watchdog branch checks message freshness and reports stale data to an external MQTT topic.

## Technologies Used

- Python virtual PLC simulator
- Modbus TCP (holding registers; local test endpoint shown in the diagram)
- IGSS V18 and its MQTT Gateway
- Mosquitto, MQTT v3.1.1
- Node-RED 5.0.9

## Implementation

The simulator produces temperature, pressure, level, heartbeat, and timestamp values. IGSS reads the simulated registers and publishes updates through the MQTT Gateway. Node-RED receives MQTT messages, normalizes the JSON payload, and provides debug/output handling. A watchdog branch checks whether updates continue to arrive and publishes a `STALE` event after a period of silence; normal updates indicate `FRESH` data.

The project also tracks data freshness and communication quality. The implementation is software-only and is intended to demonstrate integration and diagnostic concepts, not to control a real process.

## Screenshots

The architecture image above is the available project visual. No additional runtime screenshots were found among the supplied project files. Add authentic screenshots of the running IGSS mimic, Node-RED flow/dashboard, and MQTT monitoring here when available; no illustrative or generated screenshots are used.

## Testing Results

The supplied report and architecture diagram record two freshness checks:

- When the Python simulator stopped updating its heartbeat, IGSS continued publishing the last values. Node-RED marked the unchanged heartbeat as `STALE`; restarting the simulator restored `FRESH`.
- When MQTT transfer stopped, the watchdog published a `STALE` event after 6.473 seconds without incoming MQTT messages. `FRESH` messages resumed after transfer restarted.

These are the results recorded in the supplied diagram; no additional measurements or test outcomes are claimed here.

## Project Limitations

- The process source was a software simulator; there were no physical sensors or industrial PLC hardware.
- The test used local loopback endpoints as shown in the architecture diagram; it does not establish behavior on a production network.
- This prototype does not demonstrate industrial safety, redundancy, cybersecurity hardening, or production availability.
- The Python simulator source and Node-RED flow export were not present in the supplied files and are therefore not included.
- Runtime screenshots beyond the architecture diagram were not present in the supplied files.

## Documentation

- [Project page](index.html)
- [Technical report (PDF)](docs/SCADA_Test_Bench_Otan_Limited_Final_Report.pdf)
- [Architecture diagram (PNG)](docs/images/scada-architecture.png)


