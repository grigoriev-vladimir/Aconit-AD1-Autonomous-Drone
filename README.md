# Aconit AD-1 – Autonomous Flying-Wing Drone

<p align="center">
<img width="1951" height="806" alt="Aconit_AD-1_Autonomous_Drone" src="https://github.com/user-attachments/assets/7b37d9e7-9c3f-4655-879a-9456da7c2a9c" />
</p>
<p align="center"><i>Airframe during assembly – printed sections currently being bonded.</i></p>

Aconit AD-1 is an autonomous flying-wing drone able to fly to a set of GPS waypoints
by generating its own trajectory between them.
It is developed as a fourth-year engineering project at Polytech Nice Sophia (Robotics and Autonomous Systems),
and covers the full development cycle: airframe design, electronics, flight control and autonomous guidance.

## Purpose

The goal of this project is to build a fast, low-cost fixed-wing platform capable of fully autonomous flight:
given a mission defined by GPS waypoints, the onboard computer computes a smooth 3D trajectory
and the drone follows it without any manual piloting.

## Key Figure

| Parameter | Value |
|---|---|
| Maximum speed | approx. 150–160 km/h (design estimate, not yet flight-tested) |

## System Overview

| Subsystem | Description |
|---|---|
| Airframe | Double-delta flying wing, designed in Fusion 360 and 3D-printed, powered by an electric ducted fan |
| Power electronics | Custom power distribution board designed in KiCad |
| Flight controller | ESP32-S3 based board with inertial measurement unit, barometer and radio link |
| Flight control | In-house control laws: PID controllers and control-surface mixing matrices, without an off-the-shelf autopilot |
| Autonomous guidance | Mission planning from GPS waypoints, 3D trajectory generation (Bézier curves in the NED frame) and L1 guidance, running on an RDK X5 onboard computer with ROS 2 |

## Project Status

🟢 Completed  ·  🟠 In progress  ·  ⚪ Planned

| Status | Task |
|:---:|---|
| 🟢 | Airframe design and 3D printing |
| 🟢 | Power distribution board: design, PCB manufacturing, soldering and electrical testing |
| 🟢 | Flight controller and control laws (PID, control-surface mixing matrices) |
| 🟠 | Autonomous guidance on RDK X5: waypoint mission planning and ROS 2 integration |
| ⚪ | Final assembly and first flight |

## Tools and Technologies

Fusion 360 · 3D printing · KiCad · ESP32-S3 · C/C++ · Python · ROS 2 · RDK X5

## Author

**Vladimir Grigoriev** – Robotics engineering student, Polytech Nice Sophia
[LinkedIn](https://www.linkedin.com/in/vladimir-grigoriev-nice) · [GitHub](https://github.com/grigoriev-vladimir)

---

*Design files and flight software are not published in this repository.*
