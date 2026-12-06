# Electronics – Aconit AD-1

<p align="center">
<img width="1126" height="2000" alt="boards_together" src="https://github.com/user-attachments/assets/7680f0e2-6fa8-4e20-b6cc-917e430a6606" />
</p>
<p align="center"><i>Power distribution board and flight controller side by side.</i></p>

## Why two boards?

The electronics of the AD-1 is split into two custom boards, each with a dedicated role:

- **Power Distribution Board (PDB)** – the power backbone of the aircraft.
  It takes the 24 V battery input and generates every supply rail of the drone:
  24 V for the electric ducted fan, 7.4 V for the elevon servos,
  5 V for the RDK X5 onboard computer and 3.3 V for the flight controller.

- **Flight Controller** – the brain of the aircraft.
  Built around an ESP32-S3, it hosts the inertial measurement unit, the barometer
  and the radio link. It runs the control loops (PID controllers, control-surface mixing)
  that keep the drone stable and on its trajectory.

Separating power and control on two boards was a deliberate design choice:

1. **Power vs. signal isolation** – high currents (up to ~70 A at full throttle) flow through the PDB.
  Keeping them on a dedicated board, away from the sensitive IMU and barometer,
  strongly reduces electromagnetic noise on the sensors.
2. **Different design constraints** – the PDB uses wide copper traces and connectors rated for high current,
  while the flight controller is a compact, low-power logic board. Each board can be routed
  and manufactured with the rules that fit its role.
3. **Testability** – the PDB was tested on its own first, before being connected to the rest of the system.
  A fault can be isolated to one board.
4. **Modularity** – if one board evolves (new flight controller, more sensors), the other stays unchanged.

## Power Distribution Board (PDB)

<img width="1126" height="2000" alt="pdb_top" src="https://github.com/user-attachments/assets/4040ab67-590d-4754-baff-12f5a3a205b7" />

Designed in KiCad, manufactured and soldered in-house. All output rails were verified.
The PDB is the only board tested under full load so far: ~70 A under 24 V for 3 minutes.

To handle the high motor current, a thick AWG wire was soldered on the bottom side of the board
between the battery ground and the motor ground. This gives the return current a direct path
that bypasses the board's copper traces, so the high current never flows through the PCB itself
and there is no risk of burning the board. The wire is almost 1 cm thick.

### Thermal test

To check how the board behaves under load, a thermal camera was used
to monitor its temperature during the full-power test.

<img width="1080" height="1213" alt="pdb_thermal" src="https://github.com/user-attachments/assets/6f1956c4-2f12-456c-b27c-7cd6a428738a" />


The board reached **50 °C** after 3 minutes at ~70 A, which stays within
the safe operating range of its components.

## Flight Controller (PCB)

The flight controller is an ESP32-S3 based board with inertial measurement unit,
barometer and radio link, also designed in KiCad.
The board has been soldered and is currently being brought up (serial communication with the PC).
It has not been tested under load yet.
