# Project Charter: Edge-AI Machine Health Monitor

Owner: Sathvik Nama
Start date: 2026-12-20
Target for v1.0: about 24 weeks from start (early June 2027, adjusted around semester work)

## 1. Problem statement
Unplanned machine downtime is costly. Machines such as fans, pumps and motors usually show early warning signs in their vibration. This project builds a low-cost system that detects abnormal vibration and classifies the fault type on the device itself (edge AI), reports alerts over MQTT, and uses a GenAI assistant to explain each alert with cited maintenance knowledge.

## 2. Goal
Build and document a complete, tested edge-AI system, from sensor to explanation, that demonstrates embedded, signal processing, machine learning, backend and GenAI skills for placements.

## 3. In scope
- One test machine (small fan or motor) with one accelerometer
- Four conditions: normal, imbalance, loose mount, blocked airflow
- Three speed settings
- STM32F103C8T6 for sampling and on-device inference
- ESP32 as WiFi/MQTT gateway
- FastAPI backend, database, Docker Compose
- RAG + tools assistant with a measured evaluation set
- Dashboard and full documentation

## 4. Out of scope
- Multiple machines or a production fleet
- Custom PCB design
- Production-grade security (TLS, device identity)
- Mobile app
- Any work on mains-powered equipment

## 5. Success metrics (targets, measured honestly)
| Metric | Target |
|---|---|
| Fault classification on unseen sessions | Macro-F1 of 0.85 or higher, no class recall below 0.75 |
| False alarms on healthy operation | Fewer than 1 per hour after debouncing |
| On-device compute per window | Under 100 ms |
| Firmware memory | Flash under 48 KB, RAM under 14 KB |
| Sample integrity | Rate within 1%, fewer than 0.01% lost frames |
| End-to-end alert latency | Under 3 seconds |
| RAG answers fully grounded | 85% or more on the evaluation set |
| Stability | 24 hours without a crash |

## 6. Time budget
- About 2 to 3 hours per day on the project, plus daily DSA and aptitude practice
- Saturday: 3 to 4 hour deep-work block; Sunday: weekly review
- During semester with Visteon classes: reduce daily hours, not quality

## 7. Working rules
- One GitHub issue per step; one branch per set; small commits with clear messages
- Do not start the next set until the definition of done is met
- Measure before trusting any result; keep hold-out data untouched until the end
- Record every problem and fix in docs/LOG.md
- New ideas go to a "future work" list, not into the current set

## 8. Safety rules
- Use low-voltage machines only
- Secure the rig; guard moving blades; keep fingers and cables clear
- Use only small, consistent fault weights

## 9. Risks (short list)
- Sensor delivery delay: start with phone data and public datasets
- Clone or faulty Blue Pill board: test early, keep a spare if possible
- Dataset too small: collect more sessions on different days
- Model too large for flash: check size early
- Schedule slip during semester: front-load the early sets