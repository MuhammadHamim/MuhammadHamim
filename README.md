<!--
SETUP: this README.md and the assets/ folder go in a PUBLIC repo named exactly like your GitHub username
(github.com/USERNAME/USERNAME). Replace every YOUR_USERNAME below.
-->

<div align="center">

<img src="assets/header.svg" width="100%" alt="Muhammad Hamim, Embedded Firmware Engineer"/>

<br/>

![Location](https://img.shields.io/badge/Nanjing-China-0b1730?style=flat-square&labelColor=38bdf8&color=0b1730)
![Role](https://img.shields.io/badge/Firmware_Intern-WCH-0b1730?style=flat-square&labelColor=818cf8&color=0b1730)
![Goal](https://img.shields.io/badge/Goal-Independent_Embedded_Engineer-0b1730?style=flat-square&labelColor=4ade80&color=0b1730)
![Views](https://komarev.com/ghpvc/?username=YOUR_USERNAME&style=flat-square&color=0b1730&labelColor=a78bfa&label=Profile+views)

</div>

<img src="assets/divider.svg" width="100%" alt=""/>

## About

Final-year **Electronics & Information Engineering** student at **NJUPT**, from Bangladesh, and a **firmware intern at WCH** working with RISC-V microcontrollers.
I work where silicon meets software: clocks, DMA, timers, USB, linker scripts, and the bugs that live between them.

```text
focus      MCU bring-up · real-time control · flight controllers · ESC design
approach   fix the first error only · measure before guessing · write down what worked
next       Master's in embedded systems (Fall 2027) → independent embedded systems engineer
```

<img src="assets/divider.svg" width="100%" alt=""/>

## Currently

| | |
|---|---|
| **Building** | Porting **ESCape32** to **CH32V203F8U6** (RISC-V) with a one-command CMake toolchain |
| **Upstreaming** | **Rotorflight** CH32H417 support, pull request submitted |
| **Learning** | RTOS, deeper DMA / interrupt design, Altium Designer (basics so far) |
| **Applying** | Master's in embedded systems / flight-control systems, Fall 2027 |

<img src="assets/divider.svg" width="100%" alt=""/>

## Featured work

<table>
<tr>
<td width="50%" valign="top">

### Rotorflight on CH32H417
Ported **Rotorflight** (helicopter flight-controller firmware) to **WCH CH32H417**, a dual-core RISC-V MCU.

- Timer / DMA / ADC / SPI / USB drivers inside Rotorflight's shared-source `#ifdef` architecture
- Root-caused a USB enumeration bug: missing `.noncacheable` linker section, stale descriptor, wrong init order
- Added a Puya P25Q dataflash entry and an **ICM-40608 IMU driver**
- Validated on my own FC, hover-tested on a Goosky S1
- Upstream pull request submitted

`C` `RISC-V` `DMA` `MSP`

</td>
<td width="50%" valign="top">

### Custom FC + compact ESC
A **flight controller** and a **compact ESC** sized to fit the Goosky S1 together.

- Schematic → PCB layout → BOM → soldering → bring-up, designed in **EasyEDA**
- Debugged the clock source (HSE → HSI), a misplaced barometer and DShot issues
- Tuned PID, governor, tail-torque assist and RPM filtering until it flew stably

`EasyEDA` `PCB` `DShot`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ESCape32 → CH32V203
Porting the **ESCape32** ESC firmware from ARM / libopencm3 to **CH32V203F8U6** (RISC-V).

- Timer, DMA and USART resource map for a QFN20 package, checked against the datasheet
- Reproducible build: WSL2 to build, Windows to flash, CMake in place of make

`CMake` `RISC-V` `ESC`

</td>
<td width="50%" valign="top">

### Recognition
- **1st Prize**, 2025 Embedded AI Development Challenge (Jiangsu Integrated Circuit Society)
- **National 3rd Prize**, China College Students' Computer Design Competition (4C)
- Nanjing Government Scholarship ×3, Jiangsu Government Scholarship ×1
- NJUPT Scientific Research Star (2026)

</td>
</tr>
</table>

<img src="assets/divider.svg" width="100%" alt=""/>

## How I approach a port

```mermaid
flowchart LR
    A[Read SDK and<br/>reference port] --> B[Make it build<br/>first error only]
    B --> C[Bring-up<br/>clock, GPIO, USB, UART]
    C --> D[Peripherals<br/>timer, DMA, ADC, SPI]
    D --> E[Bench test]
    E --> F[Fly / run it]
    F --> G[Clean up and upstream]
    E -. bug .-> B
    F -. bug .-> C
    classDef n fill:#0b1730,stroke:#38bdf8,color:#e2e8f0;
    class A,B,C,D,E,F,G n;
```

<img src="assets/divider.svg" width="100%" alt=""/>

## Tools

<div align="center">
<img src="assets/tools.svg" width="100%" alt="Tech stack: C, C++, Python, Assembly, TypeScript, React, RISC-V, ARM Cortex-M, STM32, WCH CH32, GPIO, timers, DMA, ADC, SPI, I2C, USB, DShot, PID, EasyEDA, Altium, Makefile, CMake, Git, WSL2, VS Code"/>
</div>

<img src="assets/divider.svg" width="100%" alt=""/>

## GitHub stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=YOUR_USERNAME&show_icons=true&hide_border=true&bg_color=0b1220&title_color=38bdf8&icon_color=818cf8&text_color=cbd5e1&count_private=true" alt="GitHub stats"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=YOUR_USERNAME&layout=compact&hide_border=true&bg_color=0b1220&title_color=38bdf8&text_color=cbd5e1&langs_count=6" alt="Top languages"/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=YOUR_USERNAME&hide_border=true&background=0b1220&ring=38bdf8&fire=818cf8&currStreakLabel=38bdf8&sideLabels=cbd5e1&currStreakNum=e2e8f0&sideNums=e2e8f0&dates=94a3b8" alt="Streak"/>

</div>

<img src="assets/divider.svg" width="100%" alt=""/>

## Contact

<div align="center">

[![Email](https://img.shields.io/badge/muhammadhamim.me@outlook.com-0b1730?style=for-the-badge&logo=microsoftoutlook&logoColor=38bdf8)](mailto:muhammadhamim.me@outlook.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-muhammadhamim01-0b1730?style=for-the-badge&logo=linkedin&logoColor=38bdf8)](https://www.linkedin.com/in/muhammadhamim01)

<sub>Open to embedded firmware collaboration, open-source RISC-V ports, and master's research in embedded / flight-control systems.</sub>

</div>
