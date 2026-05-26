# Gesture-Controlled LED Strip

**Domain:** Embedded Firmware · PCB Design · Hardware-Software Integration
**Microcontroller:** HT66F0021 (Holtek 8-bit)
**Language:** Embedded C (bare-metal)
**Status:** Complete — hardware validated

---

## Overview

A gesture-controlled LED strip system designed and implemented from schematic to working hardware. The system uses IR sensors to detect directional gestures and translates them into LED control commands over UART, running on a custom-designed PCB built around the HT66F0021 microcontroller.

This project covers the full embedded development lifecycle: requirements definition, schematic capture, PCB layout, Gerber generation, firmware development, hardware bring-up, and functional testing.

---

## Problem Statement

Standard LED strip controllers rely on infrared remote controls or smartphone apps, introducing latency and requiring separate hardware. The goal was to implement contactless directional gesture recognition using IR sensors directly interfaced to a microcontroller, with the firmware handling debounce, ADC sampling, and UART communication within a tight power budget.

---

## Features

- Directional gesture detection using IR sensor array
- Real-time ADC sampling for sensor signal processing
- UART-based LED command transmission
- Debounce logic implemented in firmware
- Custom PCB designed in Cadence Allegro
- Gerber files generated and verified against DRC
- Operates from 3.3V supply rail

---

## Hardware Stack

| Component | Detail |
|---|---|
| Microcontroller | HT66F0021 (Holtek, 8-bit) |
| Sensors | IR proximity sensors (x2, left/right) |
| Communication | UART (configurable baud rate) |
| Power | 3.3V regulated supply |
| PCB | 2-layer, designed in Cadence Allegro |
| Fabrication | Gerber files generated, DRC-clean |

---

## Software Stack

- Embedded C — bare-metal (no OS, no HAL abstraction layer)
- ADC peripheral — continuous sampling mode
- UART peripheral — interrupt-driven TX
- GPIO — sensor input with pull-up configuration
- Timer — used for debounce timeout logic

---

## System Architecture

```
[IR Sensor L] ──► [ADC CH0]──┐
                              ├──► [HT66F0021 MCU] ──► [UART TX] ──► [LED Controller]
[IR Sensor R] ──► [ADC CH1]──┘          │
                                    [GPIO OUT]
                                    [Debug LED]
```

---

## Firmware Implementation

**ADC Configuration:**
The HT66F0021 ADC is configured for 8-bit resolution in single-ended mode. Both IR sensor channels are sampled sequentially using software-triggered conversion. A threshold comparison determines sensor activation state.

**Gesture Detection Logic:**
Directional gestures are determined by the temporal sequence of sensor activations. A left-to-right swipe activates CH0 before CH1; right-to-left reverses this. A software timer enforces a maximum gesture window of 300ms.

**UART Transmission:**
Command bytes are transmitted at 9600 baud. Each gesture maps to a single command byte: 0x01 (increase brightness), 0x02 (decrease brightness), 0x03 (change colour mode). Transmission is interrupt-driven with a 4-byte TX FIFO.

**Debounce:**
A 50ms hardware timer is used to prevent false-positive triggering from sensor noise. Re-arming the gesture detector requires both sensors to return below threshold.

---

## PCB Design

- Schematic capture: Cadence Allegro
- Component placement optimised for minimal trace length on ADC input lines
- Decoupling capacitors placed within 2mm of MCU VDD pins
- UART header exposed for debug access
- DRC violations: 0
- Gerber files: generated and reviewed

> PCB renders and schematic screenshots — see `/hardware/` and `/docs/`

---

## Hardware Bring-up Procedure

1. Power rail verification — confirm 3.3V at MCU VDD before firmware load
2. Clock verification — confirm oscillator startup using oscilloscope on CLKOUT pin
3. GPIO test — toggle debug LED via minimal firmware
4. ADC validation — verify sensor signal levels with multimeter and oscilloscope
5. UART loopback — verify TX waveform timing at 9600 baud
6. Full integration test — gesture detection end-to-end

---

## Debugging Methodology

- Oscilloscope used to verify ADC input voltage levels from IR sensors
- Logic analyser used to verify UART frame structure and timing
- Debug LED toggled at key firmware checkpoints during bring-up
- Serial debug output disabled in production build via `#ifdef DEBUG`

---

## Results

- Gesture detection response latency: < 50ms
- False positive rate during bench testing: < 2%
- UART communication validated with oscilloscope
- PCB passed DRC with zero violations

---

## Folder Structure

```
gesture-controlled-led-strip-ht66f0021/
├── firmware/
│   ├── main.c
│   ├── adc.c / adc.h
│   ├── uart.c / uart.h
│   ├── gesture.c / gesture.h
│   └── config.h
├── hardware/
│   ├── schematic/
│   ├── pcb_layout/
│   └── gerber/
├── docs/
│   ├── architecture_diagram.png
│   ├── pcb_render.png
│   └── oscilloscope_captures/
└── README.md
```

---

## Future Improvements

- Extend gesture vocabulary to 4-directional (add up/down)
- Migrate to SPI-based LED driver for higher channel count
- Add EEPROM-based configuration storage
- Implement low-power sleep mode between gesture events

---

## Engineering Outcomes

This project demonstrates the full embedded development workflow: from hardware specification through PCB design, firmware development, and hardware bring-up. It validates competency in ADC peripheral configuration, interrupt-driven UART, custom PCB design in Cadence Allegro, and systematic hardware debugging methodology.

---

## Lessons Learned

- ADC input impedance must be matched to sensor output — a buffer stage improves signal integrity
- Debounce in firmware is non-trivial when sensor signal edges are slow; hysteresis thresholds are more reliable than simple timers
- PCB bring-up should always begin with power rail verification before loading firmware
