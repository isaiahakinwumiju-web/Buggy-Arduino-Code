# Bluetooth Controlled Buggy

An Arduino-based buggy driven over Bluetooth using single-character commands sent from a phone app. It supports forward, reverse, left and right movement and adjustable speed.

## Features

- Bluetooth control using single-character commands
- Forward, reverse, spin left, spin right and stop
- Ten speed levels (0-9)
- Speed changes apply immediately to the current movement

## Hardware

| Component | Notes |
|---|---|
| Arduino board | [Uno / Nano / other] |
| Motor driver | TB6612-style dual driver (PWM, IN1, IN2 and STBY pins) |
| 2 x DC motors | [Motor type and voltage] |
| Bluetooth module | [HC-05 / HC-06], 9600 baud |
| Battery pack | [Number and type of batteries, voltage] |

## Pin Connections

| Function | Arduino Pin |
|---|---|
| Motor A PWM | 9 |
| Motor A IN1 | 8 |
| Motor A IN2 | 7 |
| Motor B PWM | 10 |
| Motor B IN1 | 5 |
| Motor B IN2 | 4 |
| Driver STBY | 6 |
| Bluetooth RX (Arduino receives) | 3 (connect to module TX) |
| Bluetooth TX (Arduino transmits) | 2 (connect to module RX) |

Wiring notes:

- The motor driver and Arduino must share a common ground.
- The motors should be powered from the battery pack through the driver's motor supply pin, not from the Arduino 5V pin.
- Keep pins 0 and 1 free while uploading.

## Software

- Arduino IDE
- `SoftwareSerial` library (included with the Arduino IDE)

## How It Works

The Arduino listens for characters from the Bluetooth module on a software serial port (pins 3 and 2) at 9600 baud. Each character received is converted to upper case and handled as follows:

- **Letter commands** (`F`, `B`, `L`, `R`, `S`) are stored as the last drive command and the motors respond straight away.
- **Digit commands** (`0`-`9`) change the speed, and the new speed is applied immediately to the last drive command.

Each motor is controlled by two direction pins and one PWM pin. A positive speed sets IN1 high, a negative speed sets IN2 high, and the absolute value of the speed is sent to the PWM pin. The STBY pin is held high to keep the driver enabled.

## Controls

Send these characters from a Bluetooth serial terminal or controller app (case-insensitive):

| Command | Action |
|---|---|
| `F` | Forward |
| `B` | Reverse |
| `L` | Spin left (left motor back, right motor forward) |
| `R` | Spin right (left motor forward, right motor back) |
| `S` | Stop |
| `0`-`9` | Set speed (0 = stopped, 9 = about full speed) |

Speed is calculated as the digit multiplied by 28, so `9` gives a PWM value of 252. The default starting speed is 250.

## Configuration

At the top of the sketch you can change:

- `speedVal`: the starting speed (0-255)
- `bt.begin(9600)`: the Bluetooth baud rate, if your module uses a different rate
- Pin numbers, if you wire the buggy differently

## Setup and Upload

1. Open the sketch in the Arduino IDE.
2. Select the correct board under **Tools > Board** (and **Tools > Processor** if using a Nano).
3. Select the correct port under **Tools > Port**.
4. Switch the battery pack off and disconnect the Bluetooth module while uploading.
5. Click **Upload**.
6. Reconnect the Bluetooth module, switch the battery on and pair your phone with the module.

## Troubleshooting

**Upload fails with "programmer is not responding" or "not in sync":**
- Close the Serial Monitor and any other program using the port.
- Check the correct port and board are selected.
- Try a different USB data cable.
- Switch off the battery pack and disconnect the motor driver and Bluetooth module while uploading.

**Buggy does not move:**
- Check the batteries are fresh and the correct voltage.
- Check the motor driver has its own battery supply and a shared ground with the Arduino.
- Check the Bluetooth TX and RX wires are not swapped.

##

[Ayomide Akinwumiju], [16/12/26]