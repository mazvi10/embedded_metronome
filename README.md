# ENGS 28 Final Project : Embedded Metronome

Authors: Mazvita Nhidza and Amelia Smith

Date: 11.17.26

## Project Description

## Features
- Python script to calculate the BPM of any supplied noise
- Potentiometer control of the BPM when bluetooth is disconnected
- Two LEDs that alternate at the selected BPM
- Servo that taps at the half frequency of the BPM
- Sonar sensor that detects nearby objects and activates the servo
- Seven-segment display with three display modes
  - BPM Mode: Displays the current beats per minute
  - Beat Mode: Displays "bEAt" in sync with the LEDs
  - Speed Mode: Displays the current speed setting (FAST or SLO)

## Hardware Requirements / BOM
- STM32 Nucleo-C031C6
- Two potentiometers
- Two (or more) LEDS
- HC-SR04 sonar sensor
- Tower Pro SG92R Micro Servo
- Seven-segment display
- Adafruit Bluefruit LE UART Friend
- Barrel-jack adapter
- 2 resistors (11kΩ)
- Breadboard
- Jumper wires

## Software Requirements
- STM32CubeIDE
- Embedded C

## Hardware Connections

| Component | STM32 Pin | Configuration |
| --- | --- | --- |
| Potentiometer 1 | PA0 | INPUT |
| Potentiometer 2 | PA1 | INPUT |
| LED 1 | PA5 | OUTPUT |
| LED 2 | PA6 | OUTPUT |
| Bluetooth RX | PA9 | ALTERNATE FUNCTION |
| Bluetooth TX | PA10 | ALTERNATE FUNCTION |
| Bluetooth RTS | PA11 | ALTERNATE FUNCTION |
| Bluetooth CTS | PA12 | ALTERNATE FUNCTION |
| Sonar Sensor Trigger | PB4 | OUTPUT |
|Sonar Sensor Echo | PB5 | INPUT |
|Seven-Segment Display | PB8 | OUTPUT |
|Seven-Segment Display | PB9 | OUTPUT |

## File Descriptions

| File | Description |
|------|-------------|
| `FinalProject.c` | Main program that coordinates the project components, including Bluetooth communication, potentiometer readings, LED control, servo operation, and seven-segment display updates. |
| `SonarSensor.h` | Contains the initialization and measurement functions for the ultrasonic sonar sensor. |
| `SevenSegPartial.h` | Contains functions for initializing and controlling the seven-segment display. |
| `ADC.h` | Contains functions for configuring the ADC and reading analog inputs from the potentiometers. |
| `tim.h` | Contains timer initialization, interrupt configuration, and PWM functions used to control timing and the servo motor. |
| `uart.h` | Contains functions for initializing UART communication and transmitting and receiving Bluetooth data. |
| `i2c.h` | Contains functions for initializing and managing I2C communication. |
| `ES28.h` | Contains board-specific definitions, register configurations, and utility functions used throughout the project. |

## System Architecture

```mermaid
flowchart TD
    A[Audio Input] --> B[Python BPM Detection]
    B -->|BLE| C[Adafruit Bluefruit LE]
    C -->|UART| D[STM32 Nucleo-C031C6]
    E[Potentiometer 1] -->|ADC| D
    F[Potentiometer 2] -->|ADC| D
    G[Sonar Sensor] -->|GPIO| D
    D -->|GPIO| H[Alternating LEDs]
    D -->|PWM| I[Servo Motor]
    D -->|I2C| J[Seven-Segment Display]
```

## How It Works

### 1. BPM Detection and Bluetooth Communication
We use a Python script to extract the BPM from an audio input. The BPM is then sent over Bluetooth to the Adafruit BLE UART Friend, which passes it to the STM32 through UART.

### 2. Manual BPM Control
We wanted the metronome to work even without a Bluetooth connection. When Bluetooth is disconnected, the BPM is controlled using the first potentiometer instead.

### 3. Beat Generation
When we have a credible BPM after ~8s minimum, we calculate the time between each beat using: Beat interval (ms) = 60000 / BPM

The 2 LEDs take turns lighting by toggling at the calculated interval. The servo taps at half-time, beating every other LED toggle when the red LED is on

### 4. Proximity Detection
We use the HC-SR04 sonar sensor to detect how close an object is to the metronome. When an object is close enough, the servo starts tapping.

### 5. Display Control

The second potentiometer lets the user switch between 3 different display modes:

- BPM Mode: Shows the current BPM.
- Beat Mode: Flashes "bEAt" in sync with the LEDs.
- Speed Mode: Shows "FAST" or "SLO" depending on the BPM.

## Challenges

- One of the main challenges was getting all these components to work together while keeping the metronome running regardless of whether Bluetooth was connected.
- We also had problems creating a super-accurate BPM detector, so our project works best with songs that have clear snares e.g. Neyo - Miss Independent at BPM 115

## Demo
Note: It takes about 8s for a new song's BPM to be detected
2Pac - Hit'Em Up: https://drive.google.com/drive/folders/1TurPfZruAseBhXWQL_hRLKtVLEkeWiTx?usp=sharing 
  
