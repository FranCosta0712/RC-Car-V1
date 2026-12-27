# ESP32 Wireless RC Car

A custom-built RC car controlled by an Xbox Series X controller using two ESP32 microcontrollers. The project combines wireless communication, embedded programming, motor control, power electronics, and an electronic differential.

The goal is to develop a functional RC vehicle while exploring the interaction between hardware and firmware in an embedded mechatronics system.

> **Project status:** In development. The control architecture and initial motor-driver design are planned. Hardware integration and testing are still in progress.

---

## Table of Contents

- [Project Overview](#project-overview)
- [System Architecture](#system-architecture)
- [Hardware](#hardware)
- [Electronics Architecture](#electronics-architecture)
- [Power System](#power-system)
- [Motor Control](#motor-control)
- [Wireless Communication](#wireless-communication)
- [Electronic Differential](#electronic-differential)
- [Software Architecture](#software-architecture)
- [Development Roadmap](#development-roadmap)
- [Testing and Validation](#testing-and-validation)
- [Current Limitations](#current-limitations)
- [Repository Structure](#repository-structure)

---

## Project Overview

The vehicle uses two ESP32 microcontrollers:

1. **Controller ESP32:** Receives input from an Xbox Series X controller over Bluetooth.
2. **Vehicle ESP32:** Receives wireless commands from the controller ESP32 and manages the vehicle's motors and steering.

The two microcontrollers communicate using ESP-NOW, allowing the vehicle to receive control commands without requiring a Wi-Fi router.

The vehicle uses two DC gearbox motors for propulsion and a microservo for steering.

### Main objectives

- Implement wireless controller-to-vehicle communication.
- Develop an embedded motor-control system.
- Implement differential motor control for turning.
- Control steering using a microservo.
- Design and integrate a battery-powered electrical system.
- Develop and test the system incrementally.

---

## System Architecture

### Overall architecture

```mermaid
flowchart TD
    A["Xbox Series X Controller"] -->|"Bluetooth"| B["Controller ESP32"]
    B -->|"ESP-NOW 2.4 GHz"| C["Vehicle ESP32"]
    C --> D["Motor Driver (L293D)"]
    C --> E["Steering Servo (MG90S)"]
    D --> F["Left TT Motor"]
    D --> G["Right TT Motor"]
```

### Controller side

The first ESP32 connects to the Xbox controller through Bluetooth.

Its responsibilities are:

- Read joystick positions.
- Read trigger and button inputs.
- Translate controller inputs into control commands.
- Transmit commands to the vehicle ESP32 through ESP-NOW.

### Vehicle side

The second ESP32 acts as the vehicle's main controller.

Its responsibilities are:

- Receive wireless control packets.
- Interpret throttle and steering commands.
- Calculate individual motor commands.
- Control motor direction and speed through the L293D.
- Control steering through the MG90S servo.

---

## Hardware

### Main components

| Component | Quantity | Function |
|---|---:|---|
| ESP32 DevKit V1 Type-C | 2 | Wireless communication and vehicle control |
| Xbox Series X Controller | 1 | User input |
| L293D H-bridge IC | 1 | DC motor control |
| TT DC Gearbox Motors | 2 | Vehicle propulsion |
| MG90S Microservo | 1 | Steering |
| 18650 Li-ion cells | 4 planned | Battery power |
| MB102 Breadboard Power Module | 1 | Low-power prototyping supply |

### Supporting electronics

| Component | Function |
|---|---|
| 2S battery holders or protected packs | Battery configuration |
| 2S BMS/protection circuits | Battery protection |
| 5V buck converters | Regulated logic and servo power |
| Inline fuse and holder | Battery-side overcurrent protection |
| 470–1000 µF electrolytic capacitors | Power rail stabilization |
| 100 nF ceramic capacitors | Supply decoupling and noise suppression |
| Breadboards and jumper wires | Initial circuit prototyping |
| Power connectors and wiring | Power distribution |

Component quantities and final specifications will be updated as the design is validated.

---

## Electronics Architecture

The electrical system is divided into three main sections:

1. Controller electronics.
2. Vehicle control electronics.
3. Motor and steering electronics.

### Controller electronics

The controller ESP32 receives Bluetooth input from the Xbox controller and transmits commands through ESP-NOW.

Its power system is independent of the vehicle.

### Vehicle electronics

The vehicle ESP32 is responsible for coordinating the motors and steering.

The ESP32 operates at 3.3V logic. Its VIN input will be supplied by a regulated 5V source, subject to verification of the specific development-board power requirements.

### Motor driver

The L293D provides two H-bridge channels, allowing independent direction control of the two DC motors.

The driver receives:

- Logic power through VCC1.
- Motor power through VCC2.
- Direction and enable signals from the vehicle ESP32.

The motor driver and ESP32 must share a common ground.

Detailed pin assignments and wiring will be documented in [`electronics.md`](electronics.md).

---

## Power System

The initial prototype is designed around two independent 2S lithium-ion battery packs.

Each pack consists of two matched 18650 cells connected in series.

| Parameter | 2S Li-ion |
|---|---:|
| Nominal voltage | 7.4V |
| Fully charged voltage | 8.4V |
| Typical minimum operating voltage | Depends on cell and protection specifications |

### Controller power

The controller ESP32 has its own battery supply.

The planned configuration is:

```text
2S Battery Pack
      |
      v
5V Buck Converter
      |
      v
Controller ESP32 VIN
```

### Vehicle power

The vehicle uses separate power branches for its logic/servo electronics and motor driver.

```text
             2S Battery Pack
                    |
             Main Fuse / Switch
                    |
             Power Distribution
                /         \
               /           \
              v             v
        5V Buck         Motor Supply
              |             |
         +----+----+        v
         |         |      L293D
         v         v        |
       ESP32     MG90S   DC Motors
       VIN       Servo
```

The 5V buck converter supplies the vehicle ESP32 and steering servo.

The motor supply arrangement is still subject to validation. Directly connecting a fully charged 2S pack to the L293D motor supply can expose nominally 6V TT motors to excessive voltage, depending on motor load and driver voltage drop. Motor specifications and driver thermal performance must be checked before this configuration is used.

### Power protection and decoupling

The design includes:

- A fuse close to the battery's positive terminal.
- Battery protection appropriate for the selected cells and pack.
- A regulated 5V supply for the ESP32 and servo.
- Electrolytic capacitors near the servo supply.
- Ceramic decoupling capacitors near the motor-driver supply pins.
- Noise-suppression capacitors across the brushed DC motor terminals.

The MB102 breadboard power module is intended for low-power prototyping, not as the main motor or servo power supply.

**Important:** A BMS is not a battery charger. The 2S packs require a compatible lithium-ion charging solution.

---

## Motor Control

The vehicle uses two TT DC gearbox motors controlled by an L293D.

Each motor has independent direction and speed control.

The L293D provides two full H-bridge channels:

- Channel 1 controls one motor.
- Channel 2 controls the other motor.

The ESP32 generates the control signals used to operate the driver.

### Motor control functions

The intended control functions are:

- Forward movement.
- Reverse movement.
- Left and right turns.
- Variable speed.
- Differential motor speed during turns.

### L293D limitations

The L293D is an initial prototyping solution.

Its relevant limitations include:

- A nominal continuous output rating of 600 mA per channel.
- Significant voltage drop across its bipolar output stage.
- Thermal limitations under sustained motor loads.

The actual TT motor stall current must be checked against the driver's electrical and thermal limits.

A higher-current MOSFET-based motor driver may be considered for a later revision.

---

## Wireless Communication

The two ESP32 boards communicate using ESP-NOW over the 2.4 GHz radio band.

### Communication sequence

1. The Xbox controller sends Bluetooth input to the controller ESP32.
2. The controller ESP32 reads and processes the input.
3. The controller ESP32 packages the control values into a data packet.
4. The packet is transmitted using ESP-NOW.
5. The vehicle ESP32 receives the packet.
6. The vehicle ESP32 updates motor and steering outputs.

### Planned control data

The communication packet is expected to contain:

| Data | Purpose |
|---|---|
| Throttle | Forward and reverse input |
| Steering | Left and right input |
| Sequence number | Packet ordering and validation |
| Connection/status information | Communication monitoring |

The final packet format and update frequency will be documented after implementation.

A communication timeout and neutral-output failsafe will be implemented so the vehicle stops responding to stale commands if the wireless connection is lost.

Bluetooth and ESP-NOW share the ESP32's 2.4 GHz radio resources. Their coexistence and control responsiveness must be tested.

---

## Electronic Differential

The vehicle uses two independently controlled drive motors.

Rather than relying on a mechanical differential, the vehicle will use software to adjust the speed of each motor during turns.

### Basic principle

When a vehicle turns:

- The outside wheel travels a longer distance.
- The inside wheel travels a shorter distance.

The electronic differential will account for this by commanding different motor speeds.

For example:

```text
Left turn:

Left motor  -> Lower speed
Right motor -> Higher speed
```

```text
Right turn:

Left motor  -> Higher speed
Right motor -> Lower speed
```

The final control algorithm will be developed and tuned during vehicle testing.

---

## Software Architecture

The firmware is divided into two independent programs.

### Controller firmware

Responsible for:

- Bluetooth controller connection.
- Reading joystick and button inputs.
- Input normalization.
- Control packet generation.
- ESP-NOW transmission.

### Vehicle firmware

Responsible for:

- ESP-NOW reception.
- Packet validation.
- Throttle processing.
- Steering processing.
- Differential calculations.
- Motor PWM and direction control.
- Servo positioning.
- Communication failsafe.

### Development environment

The ESP32 firmware will be developed using an ESP32-compatible development environment.

The exact libraries, framework version, controller support, and firmware dependencies will be documented as they are selected and tested.

---

## Development Roadmap

The project will be developed incrementally to make troubleshooting easier.

- [ ] **1. Hardware preparation**
  - [ ] Assemble controller ESP32.
  - [ ] Assemble vehicle ESP32.
  - [ ] Complete power distribution.
  - [ ] Verify battery and regulator outputs.

- [ ] **2. Wireless communication**
  - [ ] Establish Bluetooth connection with Xbox controller.
  - [ ] Read joystick and trigger inputs.
  - [ ] Establish ESP-NOW communication.
  - [ ] Verify packet reception and integrity.

- [ ] **3. Steering**
  - [ ] Connect MG90S servo.
  - [ ] Implement steering input mapping.
  - [ ] Test steering range and response.

- [ ] **4. Motor control**
  - [ ] Validate L293D operation.
  - [ ] Control first TT motor.
  - [ ] Control second TT motor.
  - [ ] Implement variable speed and direction.

- [ ] **5. Electronic differential**
  - [ ] Implement independent motor speed calculations.
  - [ ] Integrate steering input.
  - [ ] Test turning behavior.
  - [ ] Tune differential response.

- [ ] **6. System integration**
  - [ ] Combine wireless control, steering, and propulsion.
  - [ ] Implement communication failsafe.
  - [ ] Test under load.
  - [ ] Evaluate battery performance and thermal behavior.

- [ ] **7. Future improvements**
  - [ ] Evaluate a higher-current MOSFET motor driver.
  - [ ] Improve power distribution and wiring.
  - [ ] Replace temporary breadboard connections with a more permanent assembly.
  - [ ] Optimize control responsiveness and differential behavior.

---

## Testing and Validation

Testing will be performed on individual subsystems before full integration.

| Subsystem | Validation |
|---|---|
| Battery system | Voltage, polarity, protection, and runtime |
| 5V buck converter | Output voltage under load |
| ESP32 | Stable power and operation |
| Bluetooth | Reliable controller connection |
| ESP-NOW | Packet delivery and communication stability |
| Servo | Position accuracy and power stability |
| L293D | Motor direction, current, and temperature |
| TT motors | Startup, operating, and stall-current characterization |
| Electronic differential | Turning behavior and motor-speed response |
| Full system | Combined operation and communication-loss response |

No subsystem should be considered validated until it has been physically tested.

---

## Current Limitations

The first version prioritizes functionality and learning over optimization.

Known limitations and items requiring validation include:

- The L293D may not be suitable for the final motors depending on their current requirements.
- The 2S battery voltage varies with state of charge.
- The motor supply voltage must be validated against the TT motor specifications.
- Servo current spikes may affect the 5V power rail.
- Bluetooth and ESP-NOW coexistence may affect communication responsiveness.
- Breadboards are temporary prototyping platforms and are not suitable for high-current motor power paths.

These limitations will guide future revisions.

---

## Repository Structure

```text
esp32-rc-car/
│
├── README.md
│
├── electronics.md
│
├── controller/
│   └── README.md
│
├── vehicle/
│   └── README.md
│
├── diagrams/
│   ├── system-architecture.png
│   └── wiring-diagram.png
│
├── documentation/
│   ├── testing.md
│   └── development-notes.md
│
└── media/
    └── prototype/
```

The repository will contain circuit documentation, firmware, diagrams, test results, and development notes as the project progresses.

---

## Project Philosophy

This project is being developed as a practical embedded-systems and mechatronics exercise.

The objective is not simply to assemble a remote-controlled car, but to understand and implement the systems behind it:

- Embedded programming.
- Digital communication.
- Power electronics.
- Motor control.
- Control algorithms.
- Hardware-software integration.

Design decisions, testing results, and future improvements will be documented throughout development.
