
# Electronics – Aconit AD-1

<p align="center">
  <img src="images/electronics/boards_together.jpg" alt="PDB and flight controller side by side" width="700">
</p>
<p align="center"><i>Power distribution board (left) and flight controller (right).</i></p>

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

![PDB – top view](images/electronics/pdb_top.jpg)
![PDB – soldered board](images/electronics/pdb_soldered.jpg)

Designed in KiCad, manufactured and soldered in-house. All output rails were verified.
The PDB is the only board tested under full load so far: ~70 A under 24 V for 3 minutes.

### Thermal test

To check how the board behaves under load, a thermal camera was used
to monitor its temperature during the full-power test.

![Thermal imaging of the PDB under full load](images/electronics/pdb_thermal.jpg)

The board reached **50 °C** after 3 minutes at ~70 A, which stays within
the safe operating range of its components.

## Flight Controller (PCB)

![PCB – flight controller](images/electronics/pcb_flight_controller.jpg)

ESP32-S3 based board with IMU, barometer and radio link, also designed in KiCad.
The board has been soldered and is currently being brought up (serial communication with the PC).
It has not been tested under load yet.
