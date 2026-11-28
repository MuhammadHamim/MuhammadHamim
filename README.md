<!-- Put this file in a PUBLIC repo named exactly like your GitHub username (e.g. github.com/YOUR_USERNAME/YOUR_USERNAME). Replace every YOUR_USERNAME below. -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b132b,50:1c7ed6,100:22d3ee&height=200&section=header&text=Muhammad%20Hamim&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=Embedded%20Systems%20%C2%B7%20Firmware%20%C2%B7%20Hardware%2FFirmware%20Co-design&descSize=17&descAlignY=60" width="100%" alt="header"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=22D3EE&center=true&vCenter=true&width=700&lines=Bringing+RISC-V+MCUs+into+real+flight+controllers;Porting+firmware+%7C+Designing+PCBs+%7C+Debugging+at+register+level;Humble.+Honest.+Helpful.+Building+in+the+open." alt="Typing SVG" />
</a>

<br/>

![Location](https://img.shields.io/badge/Nanjing-China-0b132b?style=for-the-badge&logo=googlemaps&logoColor=22d3ee)
![Role](https://img.shields.io/badge/Firmware_Intern-WCH-1c7ed6?style=for-the-badge&logo=riscv&logoColor=white)
![Goal](https://img.shields.io/badge/Goal-Independent_Embedded_Engineer-22d3ee?style=for-the-badge&labelColor=0b132b)
![Profile views](https://komarev.com/ghpvc/?username=YOUR_USERNAME&style=for-the-badge&color=1c7ed6&label=PROFILE+VIEWS)

</div>

---

## 👋 About me

I'm a final-year **Electronics & Information Engineering** student at **NJUPT**, from Bangladesh 🇧🇩, and a **firmware intern at WCH** working with RISC-V microcontrollers.
I like the layer where **silicon meets software**: clocks, DMA, timers, USB, linker scripts, and the bugs that live between them.

```text
$ whoami
hamim — embedded firmware + hardware engineer (in progress)

$ cat focus.txt
MCU bring-up · RTOS · real-time control · flight controllers · ESC design

$ cat next.txt
Master's in Embedded Systems (Fall 2027) → independent embedded systems engineer
```

---

## 🚁 Featured work

<table>
<tr>
<td width="50%" valign="top">

### 🛩️ Rotorflight on CH32H417
Ported **Rotorflight** (helicopter flight-controller firmware) to **WCH CH32H417**, a dual-core RISC-V MCU, from scratch.

- Timer/DMA/ADC/SPI/USB driver work, per-MCU `#ifdef` architecture
- Fixed a USB enumeration bug (linker section + init order)
- Added support for a Puya P25Q dataflash and an ICM-40608 IMU driver
- Validated on **my own FC**, hover-tested on a Goosky S1
- Upstream pull request submitted

`C` `RISC-V` `DMA` `MSP` `Rotorflight`

</td>
<td width="50%" valign="top">

### 🔧 Custom FC + compact ESC
Designed the **flight controller** and a **compact ESC** sized to fit the Goosky S1 together with my own FC.

- Schematic → PCB layout → BOM → soldering → bring-up
- Debugged clock source (HSE → HSI), sensor wiring, DShot
- Tuned PIDs, governor and tail settings to a stable flight

`Altium` `PCB` `DShot` `Hardware debugging`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ⚡ ESCape32 → CH32V203
Porting the **ESCape32** ESC firmware from ARM/libopencm3 to **CH32V203F8U6** (RISC-V) with a reproducible CMake + toolchain setup.

- Timer / DMA / USART resource mapping on a QFN20 part
- One-command toolchain install, WSL2 build + Windows flash

`CMake` `RISC-V` `ESC` `Toolchains`

</td>
<td width="50%" valign="top">

### 🏆 Competitions
- 🥇 **1st Prize**: 2025 Embedded AI Development Challenge (Jiangsu Integrated Circuit Society)
- 🥉 **National 3rd Prize**: China College Students' Computer Design Competition (4C)
- 🎓 Multiple Nanjing & Jiangsu government scholarships

</td>
</tr>
</table>

---

## 🧰 Tech stack

<div align="center">

**Languages & Firmware**

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Assembly](https://img.shields.io/badge/Assembly-0b132b?style=for-the-badge&logo=gnu&logoColor=22d3ee)

**Platforms & Architectures**

![RISC-V](https://img.shields.io/badge/RISC--V-283272?style=for-the-badge&logo=riscv&logoColor=white)
![ARM](https://img.shields.io/badge/ARM_Cortex--M-0091BD?style=for-the-badge&logo=arm&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![WCH](https://img.shields.io/badge/WCH_CH32-c0392b?style=for-the-badge)

**Tools**

![Altium](https://img.shields.io/badge/Altium_Designer-A5915F?style=for-the-badge)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux_/_WSL2-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)

**Web (side projects)**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)

</div>

---

## 🔬 What I work on

| Layer | Things I do |
|---|---|
| **MCU bring-up** | Clock trees, startup/linker scripts, vendor SDK → firmware port |
| **Peripherals** | GPIO, timers, DMA, ADC, SPI/I²C, USART, USB CDC |
| **Real-time control** | PID tuning, governors, RPM filtering, DShot / bidirectional telemetry |
| **Hardware** | Schematic, PCB layout, BOM, soldering and bring-up |
| **Process** | Build-error triage, reproducible toolchains, upstreaming to open source |

---

## 📊 GitHub stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=YOUR_USERNAME&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0b132b&title_color=22d3ee&icon_color=1c7ed6&count_private=true" alt="stats"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=YOUR_USERNAME&layout=compact&theme=tokyonight&hide_border=true&bg_color=0b132b&title_color=22d3ee&langs_count=6" alt="top languages"/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=YOUR_USERNAME&theme=tokyonight&hide_border=true&background=0b132b&ring=22d3ee&fire=1c7ed6&currStreakLabel=22d3ee" alt="streak"/>

</div>

---

## 🤝 Let's connect

<div align="center">

[![Email](https://img.shields.io/badge/Email-0b132b?style=for-the-badge&logo=gmail&logoColor=22d3ee)](mailto:muhammadhamim.me@outlook.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muhammadhamim01)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@Botronixbd)
[![Facebook](https://img.shields.io/badge/Botronix-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://facebook.com/botronix)

<sub>Open to: embedded firmware collaboration · open-source RISC-V ports · master's research in embedded / flight-control systems</sub>

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:22d3ee,50:1c7ed6,100:0b132b&height=100&section=footer" width="100%" alt="footer"/>
