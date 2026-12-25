# Smart Rugged Communicator for Maintenance Technicians

A portable ESP32-S3 communicator for industrial maintenance teams.

> **Status: early stage.** This README describes the planned design. The features below are not implemented yet.

## Why

Technicians in the field need to receive tasks, document faults and report back to the maintenance management system (CMMS). This project aims to do that with one affordable, rugged device.

## Planned features

- Thermal imaging (MLX90640-type sensor) and photo capture
- Task messaging with acknowledgement
- Dispatch by danger level (low, medium, high, extreme) based on FMEA scores (RPN = Severity × Occurrence × Detectability)
- Staffing, equipment and lockout/tagout (LOTO) rules for each level
- Timed escalation between technicians and atomic claiming of shared tasks
- Work order creation and tracking in a CMMS (for example Atlas CMMS)
- MTTR, MTBF, availability, Pareto charts and FMEA tables from intervention history

## Planned architecture

1. **Device:** ESP32-S3, touchscreen, glove-friendly buttons, thermal sensor, camera, sound, vibration and LED alerts, protected battery, 3D-printed enclosure
2. **Local server:** MQTT broker, REST/HTTPS API, database, supervisor dashboard, Docker
3. **CMMS adapter:** links work orders to assets

## Roadmap

- [ ] Literature review
- [ ] Architecture and detailed design
- [ ] Hardware and software prototype
- [ ] Thermal calibration and dispatch rules
- [ ] CMMS integration and experimental validation
- [ ] Final report

## Context

Final-year engineering team project (2026–2027), Industrial Engineering department (Maintenance and Reliability of Industrial Systems), ENSTI Annaba, Algeria.
