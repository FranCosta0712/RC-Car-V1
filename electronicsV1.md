
# Electronics Documentation

## 1. Electronic Components

### Microcontrollers and Communication
- [x] 2x ESP32 DevKit V1 Type-C (ESP32-WROOM-32)
- [x] 1x Xbox Series X Controller
- [x] 1x Bluetooth connection (Controller to ESP32)
- [x] ESP-NOW communication (Controller ESP32 to Car ESP32)

### Motor and Steering Control
- [x] 1x L293D H-Bridge IC
- [ ] 2x TT DC Gearbox Motors
- [ ] 1x MG90S Metal Gear Microservo
- [x] H-Bridge control logic designed

### Power Components

#### Controller Power
- [ ] 2x 18650 Lithium-Ion Cells (matched pair)
- [ ] 1x 2S 18650 Battery Holder (series configuration)
- [ ] 1x 2S BMS / Battery Protection Circuit
- [ ] 1x 5V Buck Converter
- [ ] 1x Compatible 2S Lithium-Ion Charger
- [ ] 1x Power Switch
- [ ] 1x Inline Fuse and Holder

#### Car Power
- [ ] 2x 18650 Lithium-Ion Cells (matched pair)
- [ ] 1x 2S 18650 Battery Holder (series configuration)
- [ ] 1x 2S BMS / Battery Protection Circuit
- [ ] 1x 5V Buck Converter (ESP32 + Servo)
- [ ] 1x Compatible 2S Lithium-Ion Charger
- [ ] 1x Power Switch
- [ ] 1x Inline Fuse and Holder

### Supporting Electronics
- [ ] 2x 470–1000uF Electrolytic Capacitors
- [ ] 4x 100nF Ceramic Capacitors
- [ ] Power distribution terminals/connectors
- [ ] Appropriate gauge hookup wire
- [x] Jumper wires
- [ ] Heat-shrink tubing
- [x] MB102 Breadboard Power Supply Module
- [x] Breadboards

---

## 2. System Architecture

The electronic system consists of two independent ESP32 microcontrollers.

### 2.1 Controller Unit

An Xbox Series X controller connects via Bluetooth to the first ESP32 DevKit V1.

The controller ESP32:
- Receives gamepad inputs through Bluetooth.
- Processes joystick and trigger values.
- Transmits control packets to the car ESP32 using ESP-NOW.

**Communication:**
- Xbox Controller → ESP32: Bluetooth.
- Controller ESP32 → Car ESP32: ESP-NOW (2.4GHz).

**Power:**

2S 18650 Battery Pack (7.4V nominal, 8.4V fully charged)
→ Fuse and Power Switch
→ 5V Buck Converter
→ ESP32 VIN (5V input)

---

### 2.2 RC Car Electronics

The second ESP32 DevKit V1 receives control packets through ESP-NOW.

It controls:
- L293D H-Bridge for motor speed and direction.
- MG90S servo for steering.
- Electronic differential calculations.

---

## 3. Power Distribution

The RC car uses one independent 2S battery pack.

The battery output is divided into two power branches.

### 3.1 Logic and Steering Supply

2S Battery Pack
→ Fuse and Power Switch
→ 5V Buck Converter
→ ESP32 VIN
→ MG90S Servo (5V power)

The same 5V converter supplies the ESP32 and steering servo.

The servo signal is controlled by an ESP32 GPIO.

A 470–1000uF electrolytic capacitor is placed near the servo power connection to reduce voltage dips caused by current spikes.

### 3.2 Motor Supply

2S Battery Pack
→ Motor Power Regulator (provisionally 6V)
→ L293D VCC2 (Pin 8)
→ TT Gearbox Motors

The motor regulator provides a separate supply for the drive motors.

Its final voltage and current rating depend on the motor specifications and the L293D voltage drop.

### 3.3 L293D Supply Connections

| L293D Pin | Function | Connection |
|---|---|---|
| 1 | Enable 1,2 | ESP32 PWM GPIO |
| 2 | Input 1 | ESP32 GPIO |
| 3 | Output 1 | Motor 1 terminal |
| 4, 5 | Ground | Common GND |
| 6 | Output 2 | Motor 1 terminal |
| 7 | Input 2 | ESP32 GPIO |
| 8 | Motor Supply (VCC2) | Motor power regulator |
| 9 | Enable 3,4 | ESP32 PWM GPIO |
| 10 | Input 3 | ESP32 GPIO |
| 11 | Output 3 | Motor 2 terminal |
| 12, 13 | Ground | Common GND |
| 14 | Output 4 | Motor 2 terminal |
| 15 | Input 4 | ESP32 GPIO |
| 16 | Logic Supply (VCC1) | Regulated 5V |

All grounds must be connected together:
- Battery negative
- 5V buck converter GND
- Motor regulator GND
- ESP32 GND
- Servo GND
- L293D GND

---

## 4. Power System Specifications

### 2S Lithium-Ion Battery Pack

| Parameter | Value |
|---|---|
| Cell type | 18650 Lithium-Ion |
| Configuration | 2S (two cells in series) |
| Nominal voltage | 7.4V |
| Fully charged voltage | 8.4V |
| Number of cells | 2 per pack |

Two independent packs are planned:
- One for the controller ESP32.
- One for the RC car.

### 5V Logic and Servo Supply

The 5V buck converter supplies:
- ESP32 DevKit V1 VIN.
- MG90S servo.

The converter must support the combined peak current of both devices.

### Motor Supply

The motor power supply is provisionally designed around 6V TT motors.

The L293D introduces a voltage drop between its motor supply and outputs. Therefore, the actual voltage reaching the motors will be lower than the voltage at VCC2.

The motor supply must be verified against:
- Motor rated voltage.
- Motor stall current.
- L293D current rating.
- L293D thermal dissipation.

---

## 5. Electrical Design Considerations

- ESP32 GPIO operates at 3.3V logic.
- ESP32 VIN receives regulated 5V only if supported by the board revision.
- Never connect 5V to the ESP32 3V3 pin.
- The L293D logic supply and motor supply are independent.
- The servo must not be powered from the ESP32 3.3V output.
- Motor current must not pass through breadboard power rails.
- All system grounds must share a common reference.
- Add decoupling capacitors near the servo and motor driver.
- Battery protection and charging must be compatible with a 2S lithium-ion configuration.

---

## 6. Pending Electrical Verification

- [ ] Verify exact TT motor stall current.
- [ ] Confirm L293D current and thermal suitability for both motors.
- [ ] Verify 5V buck converter peak current capacity.
- [ ] Confirm ESP32 VIN input specification.
- [ ] Verify 2S battery protection and charging configuration.
- [ ] Test Bluetooth and ESP-NOW coexistence.
- [ ] Measure motor supply voltage under load.
- [ ] Test servo-induced voltage fluctuations.
