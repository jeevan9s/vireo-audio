# vireo

Audio interface for recording and live monitoring. 

### Status

> - Schematics are finished, PCB is currently in development
> - Brainstorming firmware architecture
> - Writing documentation

<details>
<summary><strong>Table of Contents</strong></summary>

- [vireo](#vireo)
    - [Status](#status)
  - [Overview](#overview)
  - [Features](#features)
  - [Implementation](#implementation)
  - [Architecture](#architecture)
    - [Power](#power)
    - [Analog Frontends](#analog-frontends)
    - [Source Selection](#source-selection)
    - [Gain Stage](#gain-stage)
    - [Digital Audio](#digital-audio)
    - [User Interface Deck](#user-interface-deck)
  - [Hardware](#hardware)
  - [Firmware](#firmware)

</details>

I built Vireo because I wanted to design my own audio interface for recording mics and instruments. 

<table>
  <tr>
    <td width="50%">
      <img src="/media/sch_gif.gif">
    </td>
  </tr>
</table>

## Overview

In general, I am inclined to build systems that I can use, and further to ones that reflect my interests. 

Music is essential to me, and building equipment that bridge sound and eleectronics felt like a natural direction.
I wanted to design a piece of studio hardware from the ground up and see audio at a lower level rather than rely on a commercial box. 

Vireo is a desktop USB audio interface handling up to two channels of mic and instrument inputs, supporting studio monitor and headphone outputs, and a dedicated control deck for live metering and adjustments. 
The design is based on a STM32H7, interfacing with programmable gain stages and a discrete codec architecture. 

## Features

- Dual balanced XLR/TS inputs with custom AFE chains, automatic source detection, Hi-Z switching, and soft-start +48V phantom power.
- STM32H7-driven audio pipeline with programmable gain, ADC/DAC conversion, and low-latency USB streaming over SAI/I²S.  
- Balanced studio monitor and headphone jack outputs.
- Modular control deck with custom OLED and rotary encoder circuitry.

## Implementation

The board and its schematics are being designed in `KiCad 10`. 

For firmware, I'm using the `STM32 HAL`.

## Architecture

<p align="center">
  <img src="/media/vireo-arc.png" width="850">
</p>

Vireo follows a sequential architecture with several split and shared paths. 

This structure is described by the different stages of the overall process, such as signal treatment and protection, programmable gain, and the ADC/DAC phases. Other components like user interaction (deck board) are treated as external forces that provide control indirectly. 

### Power 

<p align="center">
  <img src="/media/power-arc.png" width="850">
</p>

### Analog Frontends

<p align="center">
  <img src="/media/inputAFE-arc.png" width="500">
</p>

### Source Selection

<p align="center">
  <img src="/media/source-detect-arc.png" width="500">
</p>

### Gain Stage

<p align="center">
  <img src="/media/gain-arc.png" width="500">
</p>

### Digital Audio 

<p align="center">
  <img src="/media/digi-audio-arc.png" width="500">
</p>

### User Interface Deck

<p align="center">
  <img src="/media/deck-arc.png" width="350">
</p>

## Hardware
- documentation coming soon

## Firmware
- documentation will follow development

---
*Jeevan Sanchez, 2026*
