# ZigBee Data Pipeline with Node-RED

Challenge project for the Internet of Things course at Politecnico di Milano. The project implements a pipeline that routes ZigBee data over MQTT to CSV files, a dashboard and ThingSpeak, developed as a Node-RED flow. The repository contains the flow, its input and output files and the challenge report.

---

## Overview

The goal of this project was to build a data pipeline in Node-RED around a ZigBee packet capture exported to CSV. A first branch publishes a random ID on an MQTT topic every second, while a second branch uses each ID to select a packet from the capture.

ZigBee Cluster Library (ZCL) packets are republished to per-device MQTT topics, and their power, current and voltage values are saved to CSV and plotted on dashboard charts. Link Status packets are used to build a table of outgoing link costs, which are sent to a ThingSpeak channel through its HTTP API.

---

## Project Structure

- `Flow/`: Contains the Node-RED flow and its input and output files.
  - `nodered.txt`: Exported Node-RED flow (JSON), ready to be imported.
  - `Input/challenge3.csv`: ZigBee packet data used as input.
  - `Output/`: Contains the CSV files produced by the flow.
    - `id_log.csv`: Log of the generated IDs and their timestamps.
    - `filtered_elems.csv`: Active power, RMS current and RMS voltage values extracted from ZCL packets.
    - `outgoing_cost.csv`: Outgoing link costs between ZigBee nodes, taken from Link Status packets.
- `Deliverables/`: Contains the challenge report.

---

## How to Run

1. Install Node-RED with the `node-red-dashboard` package and start a local MQTT broker (for example, Mosquitto) on `localhost`.
2. In the Node-RED editor, open the menu, choose Import and paste the content of `Flow/nodered.txt`.
3. Update the paths in the file nodes so they point to `Flow/Input/challenge3.csv` and to the output CSV files, and set your ThingSpeak Write API key in the ThingSpeak node.
4. Deploy the flow. It starts generating IDs and stops automatically after 200 messages.

---

## Documentation

- [Challenge report](Deliverables/Report.pdf)
- [ThingSpeak channel](https://thingspeak.mathworks.com/channels/3376934) with the published outgoing link costs

---

## Technologies

- Node-RED
- JavaScript
- MQTT
- ZigBee
- ThingSpeak

---

## License

This project is released under the [MIT License](LICENSE).

---

## Notes

This project was developed as part of the Internet of Things course at Politecnico di Milano. The flow and report are provided for educational purposes.

---

## Acknowledgements

This project was developed in collaboration with Gabriele Clara Di Gioacchino.
