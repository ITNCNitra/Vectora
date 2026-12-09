# VECTORA
## ESP32 Bluetooth-Controlled RC Car

VECTORA is a Bluetooth-controlled robotic car powered by an **ESP32 board** and an **L298N dual H-bridge motor driver**. It uses the **Dabble mobile application** and its built-in GamePad module to control the robot wirelessly.

The ESP32 processes directional commands received through Bluetooth and controls the motors using GPIO and Pulse Width Modulation (PWM) signals.

---

## Features

- Wireless Bluetooth connectivity.
- Dabble mobile application integration.
- Four-direction movement: Forward, Backward, Left, and Right.
- Dual-channel motor control.
- PWM-based motor control.
- Supports both 2WD and 4WD configurations.

---

## Hardware Requirements

| Component | Specification | Quantity |
|---|---|---|
| Microcontroller | ESP32 Development Board (38-pin) | 1 |
| Motor Driver | L298N Dual H-Bridge | 1 |
| DC Motors | DC Gear Motors | 2 or 4 |
| Power Supply | 7–12V DC | 1 |
| Controller | Smartphone with Dabble | 1 |
| Connections | Jumper wires | As needed |
| Chassis | 2WD or 4WD chassis | 1 |

---

### ESP32 to L298N Connections

| ESP32 GPIO | L298N Pin | Function |
|---|---|---|
| GPIO 22 | ENA | Right motor PWM |
| GPIO 16 | IN1 | Right motor direction |
| GPIO 17 | IN2 | Right motor direction |
| GPIO 23 | ENB | Left motor PWM |
| GPIO 18 | IN3 | Left motor direction |
| GPIO 19 | IN4 | Left motor direction |
| GND | GND | Common ground |

### Motor Connections

| L298N Output | Motor Group |
|---|---|
| OUT1 – OUT2 | Right motor(s) |
| OUT3 – OUT4 | Left motor(s) |

### 2WD and 4WD Configurations

VECTORA supports two motor configurations:

- **4WD Configuration:** Uses four DC motors, with two motors connected to each motor driver channel (one pair for each side).
- **2WD Configuration:** Uses only two DC motors, with one motor connected to each motor driver channel (one motor for each side).

The 2WD configuration provides a simpler hardware setup while maintaining the same directional control functionality. This configuration has also been successfully tested by ITNC.

No changes to the motor control logic are required when switching between these configurations, provided the motor connections follow the same left-right channel arrangement.

### Power Configuration

- Connect the external 7–12V DC supply to the L298N motor power input.
- Connect the power supply GND to the L298N GND.
- Connect ESP32 GND to the motor driver GND.
- Power the ESP32 through USB or an appropriate regulated power source.
- Ensure the power supply and motor driver can handle the combined motor current.

**Note:** Check the L298N regulator jumper and power configuration before connecting the supply. Never connect the external motor supply directly to the ESP32 3.3V pin.

---

## Software Requirements

- Arduino IDE
- ESP32 Board Package
- DabbleESP32 Library
- Dabble Mobile Application

### Required Library

Install the `DabbleESP32` library before compiling the program.

The following definitions enable the Dabble GamePad module:

```cpp
#define CUSTOM_SETTINGS
#define INCLUDE_GAMEPAD_MODULE
#include <DabbleESP32.h>
```

**Compatibility:** The provided source code uses the Arduino-ESP32 Core 2.x LEDC PWM API (`ledcSetup()` and `ledcAttachPin()`). Arduino-ESP32 Core 3.x requires updated PWM initialization functions.

### Bluetooth Configuration

The Bluetooth device name is configured as:

```cpp
Dabble.begin("MyBluetoothCar");
```

---

## Control Mapping

| Dabble GamePad | Right Motor | Left Motor | Movement |
|---|---|---|---|
| Up | Forward | Forward | Forward |
| Down | Backward | Backward | Backward |
| Left | Forward | Backward | Turn Left |
| Right | Backward | Forward | Turn Right |
| No Input | Stop | Stop | Stop |

The motor speed is controlled using 8-bit PWM with a maximum value of 255.

---

## Getting Started

1. Install the Arduino IDE and ESP32 board package.
2. Install the `DabbleESP32` library.
3. Open `ESP32_Bluetooth_Car.ino`.
4. Connect the ESP32 to your computer using a USB cable.
5. Select the appropriate ESP32 board and COM port.
6. Upload the program to the ESP32.
7. Connect the motors and power supply according to the wiring diagram.
8. Install and open the Dabble application on your smartphone.
9. Connect to the Bluetooth device named `MyBluetoothCar`.
10. Open the GamePad module and start controlling VECTORA.

---

## Credits and References

The wiring configuration and original program implementation were adapted from a tutorial by **CNC STORE BANDUNG** on YouTube.

This repository documents the ESP32-based implementation and hardware configuration of VECTORA.

---

## License

This project is distributed under the MIT License. See the `LICENSE` file for details.
