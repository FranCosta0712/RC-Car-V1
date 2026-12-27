# Dual-ESP32 RC Car with Electronic Differential

A custom 3D-printed RC car driven by two rear DC gearbox motors, controlled via an Xbox Bluetooth gamepad bridged over a long-range dual-ESP32 **ESP-NOW** link. Currently running a breadboard **L293D** prototype with planned upgrades to a **2A L298N H-bridge** and custom **KiCad PCB**.

---

## Features
- **Long-Range Wireless Control:** Handheld ESP32 pairs to an Xbox Series X controller over Bluetooth (`Bluepad32`) and relays commands to the car's ESP32 via **ESP-NOW** (100–200m+ line-of-sight).
- **Electronic Differential Drive:** Dual rear yellow TT gearbox motors driven independently with PWM mixing so the outer wheel speeds up and the inner wheel slows down during turns.
- **Custom 3D-Printed Mechanics:** Fully custom-printed chassis, wheel mounts, and front servo-actuated steering linkage.
- **Fail-Safe Cutoff:** Receiver stops both drive motors automatically if ESP-NOW packets drop for more than 500 ms.

---

## Electronic System Architecture

```text
[Xbox Controller] ──(Bluetooth)──► [ESP32 #1: Handheld] ──(ESP-NOW, 2.4 GHz)──► [ESP32 #2: Car]
                                                                                     │
                                                                 ┌───────────────────┴───────────────────┐
                                                                 ▼                                       ▼
                                                        [L293D H-Bridge]                         [Steering Servo]
                                                        ├── Left TT Motor (PWM)                  (GPIO 13)
                                                        └── Right TT Motor (PWM)
