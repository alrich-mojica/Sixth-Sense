# Sixth Sense: Ultrasonic Navigation Device for the Visually Impaired

A rechargeable assistive device that senses obstacles with ultrasound and warns the user through vibration. The closer the obstacle, the more intense the vibration pattern.

Built with **Arduino**.

---

## 🏆 Award

**Rank 5**, School Arduino Exhibit 2025

---

## Overview

Sixth Sense measures the distance to objects in front of its ultrasonic sensor and turns that distance into a vibration pattern the user can feel. A buzzer gives sound cues for startup and charging.

## Features

- 📡 **Obstacle detection** using an ultrasonic sensor, for objects up to about 4 meters away.
- 📳 **Three vibration patterns** that show how near an obstacle is.
- 🔋 **Rechargeable battery** with a TP4056 charging module.
- 🔔 **Sound cues** at startup, when plugged in, and when unplugged.
- ⏸️ **Charging pause**: detection and vibration stop while the device is charging.

## Vibration Patterns

| Distance | Vibration | Timing (on / off) |
|---|---|---|
| 100 cm or less | Near-continuous | 100 ms / 0 ms |
| 101 to 200 cm | Medium pulses | 50 ms / 50 ms |
| 201 to 400 cm | Short, light pulses | 20 ms / 80 ms |
| Over 400 cm or no echo | Off | None |

## Sound Cues

| Event | Sound |
|---|---|
| Power on (not charging) | 3 beeps |
| Power on (charging) | 2 beeps, then a rising melody |
| Plugged in | Rising melody |
| Unplugged | Falling melody, then 3 beeps |

The beeps show whether the device is charging. They do not measure the battery level.

## Hardware

- Arduino board
- Ultrasonic sensor (such as the HC-SR04)
- Vibration motor, driven through a transistor or motor driver
- Buzzer that can play tones
- TP4056 charging module
- Rechargeable lithium battery
- Jumper wires and enclosure

## Wiring

| Component | Pin | Arduino Pin |
|---|---|---|
| Ultrasonic sensor | Trig | D8 |
| Ultrasonic sensor | Echo | D6 |
| Vibration motor driver | Input | D12 |
| Buzzer | Signal | D2 |
| TP4056 charge status circuit | Output | D13 |

The code reads **HIGH on D13 as charging**. The TP4056 `CHRG` pin itself is active LOW, so the signal needs to be inverted before it reaches D13.

## Getting Started

1. Clone or download this repository.
2. Wire the components as shown above.
3. Open the sketch in the [Arduino IDE](https://www.arduino.cc/en/software). No extra libraries are needed.
4. Select your board and port, then upload.

## Usage

1. Unplug the charger and power on the device.
2. Wait for the 3 beeps.
3. Point the sensor forward and walk slowly.
4. Change direction or slow down as the vibration gets stronger.

## Limitations

This is a school prototype. It does **not** replace a white cane, guide dog, or mobility training. It may miss stairs, holes, drop-offs, thin or soft objects, and obstacles outside the sensor's narrow view.

## About This Project

We developed this device for our school's Arduino Exhibit 2025, to explore how simple electronics can help people with visual impairment notice obstacles.

## License

No license specified.
