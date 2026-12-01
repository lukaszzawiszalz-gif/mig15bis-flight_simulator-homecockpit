# MiG-15bis Flight Simulator Homecockpit

A custom engineering project focused on building a physical homecockpit for the **DCS World (MiG-15bis)** flight simulator. 

The goal of this project is to combine a passion for aviation with hardware engineering, embedded programming, and systems integration—emphasizing precision and a non-standard approach to structural problem-solving.

## About the Project
Instead of relying on commercial, off-the-shelf solutions, the majority of the instruments, control elements, and the structural frame are custom-designed, wired, and assembled from scratch. The cockpit interfaces with the simulator using custom microcontroller setups (Arduino) and DCS-BIOS.

## Current Status & Progress
Work is actively in progress, with periodic updates being added as new subsystems come online:

- [ ] **Custom Flight & Engine Instruments (20/23 Completed)**
  <details>
  <summary>Click to expand full instrument list</summary>

  - [x] **VD-17** Altimeter
  - [ ] **KUS-1200** Airspeed Indicator
  - [ ] **AGK-47B** Attitude Indicator (Artificial Horizon)
  - [x] **VAR-75** Vertical Velocity Indicator
  - [x] **ARK-5 SUP-7** Automatic Direction Finder (ADF)
  - [ ] **DGMK-3** Gyromagnetic Compass Indicator
  - [x] **TE-15** Electrical Tachometer
  - [x] **TGZ-47** Exhaust Gas Temperature (EGT) Gauge
  - [x] **VA-340** Volt-/Ammeter *(Upper & Lower Needles)*
  - [x] **EM-10** Electrical Fuel & Oil Pressure Gauge 
  - [x] **KES-857** Fuel Quantity Meter
  - [x] **Mach Number Indicator (M=0.95)** *(Needle & Rotating Dial)*
  - [x] **MK-12** Oxygen Pressure Gauge
  - [x] **IK-14** Oxygen Flow Indicator
  - [x] **Dual-Pointer Brake Pressure Gauge**
  - [x] **Hydraulic Actuator Pressure Gauge**
  - [x] **Utility Hydraulic System Pressure Gauge**
  - [x] **Main Pneumatic System Pressure Gauge**
  - [x] **Emergency Landing Gear Pneumatic Pressure Gauge**
  - [x] **Emergency Flaps Pneumatic Pressure Gauge**
  - [x] **Landing Gear Position Indication Panel**

  </details>

- [x] **Instrument Calibration & Range Mapping:** Calibrated each instrument to match its operational flight envelope, defining precise working ranges and input-to-output ratios.
- [ ] **Structural Frame & Cockpit Layout (In Progress):**
  - [x] **Control Stick & Pedals:** Mechanical structures built and integrated.
  - [ ] **Main Instrument Panel:** Currently cutting and fitting the structural front panel template where the instruments will be mounted.
  - [ ] **Side Consoles (Left & Right):** Structural framing and layout planned for secondary switches and avionics controls.
- [ ] **Mechanical Flight Controls (In Progress):**
  - [ ] Landing Gear Lever
  - [ ] Flaps Lever
  - [ ] Fuel Shut-off Valve
  - [ ] Throttle
- [ ] **Final Wiring & Systems Integration:** Connecting all sub-assemblies into the main cockpit frame.

## Future Phases
- **Avionics Consoles:** Future development will include custom panels for the radio compass (ARK-5) and communication radio.

* ## Media & Demos
* **Right Electrical Distribution Panel Test:** [Watch Demo on YouTube Shorts](https://youtube.com/shorts/-R25nLQ7j3c) — Functional test showing real-time hardware-to-simulator switch actuation in DCS World, including automatic state synchronization when the simulation is unpaused after changing physical switch positions during pause.
* **IK-14 Oxygen Flow Indicator ("Blinker") Test:** [Watch Demo on YouTube](https://youtu.be/ACML4MuDFl0?si=A9Ghy_EHFBYSHi9F) — Functional bench test verifying the mechanical shutter actuation and movement range.
* **RV-2 Radio Altimeter Mechanical Test:** [Watch Demo on YouTube](https://youtu.be/8bui33GqmQY?si=2N6Uw29IdyoZYbht https://youtu.be/q7tWZlmsHiE?si=27g4xv4wN3w9T8gW) — Bench test verifying the mechanical actuation of the moving scale and pointer needle.
