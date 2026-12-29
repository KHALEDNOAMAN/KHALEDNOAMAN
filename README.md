<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:00d4ff,100:7c3aed&height=200&section=header&text=Khaled%20Noaman&fontSize=45&fontColor=ffffff&fontAlignY=35&desc=Computer%20Engineering%20%E2%80%A2%20Embedded%20Systems%20%E2%80%A2%20Robotics%20%E2%80%A2%20Open%20Source&descSize=16&descAlignY=55&animation=fadeIn" width="100%"/>

<br/>

<img src="https://img.shields.io/badge/Computer_Engineer-0d1117?style=for-the-badge&logo=processingfoundation&logoColor=00d4ff" />
<img src="https://img.shields.io/badge/Open_Source_Projects-0d1117?style=for-the-badge&logo=opensourceinitiative&logoColor=7c3aed" />
<img src="https://img.shields.io/badge/Available_for_Hire-0d1117?style=for-the-badge&logo=handshake&logoColor=00ff88" />

<br/>

<a href="https://github.com/KHALEDNOAMAN?tab=repositories"><img src="https://img.shields.io/badge/Networking-00D4FF?style=for-the-badge&logo=cisco&logoColor=white" /></a>
<a href="https://github.com/KHALEDNOAMAN?tab=repositories"><img src="https://img.shields.io/badge/Embedded_Systems-00979D?style=for-the-badge&logo=arduino&logoColor=white" /></a>
<a href="https://github.com/KHALEDNOAMAN?tab=repositories"><img src="https://img.shields.io/badge/Cloud_Infrastructure-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" /></a>

</div>

---

<div align="center">

<h3>I build across firmware, networking and the web.<br/>Where I go deep is <b>embedded systems and control</b>.</h3>

<sub>control loops · state estimation · proving a system behaves before it leaves the bench</sub>

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/mission-dark.svg"/>
  <img src="./assets/mission-light.svg" alt="Animated mission map: a quadcopter flies a loop through four waypoints named DroneCtrl, AutoPilot, RoboArm and RISC-16bit, an attitude indicator banks with each turn, and a card shows each project's key numbers on arrival" width="100%"/>
</picture>

<br/>

<img src="https://img.shields.io/badge/control_loop-250_Hz-0d1117?style=for-the-badge&labelColor=161b22&color=00d4ff" />
<img src="https://img.shields.io/badge/estimator-4--state_EKF-0d1117?style=for-the-badge&labelColor=161b22&color=7c3aed" />
<img src="https://img.shields.io/badge/host_tests-53_passing-0d1117?style=for-the-badge&labelColor=161b22&color=00ff88" />
<img src="https://img.shields.io/badge/fault_scenarios-9-0d1117?style=for-the-badge&labelColor=161b22&color=00d4ff" />
<img src="https://img.shields.io/badge/Monte_Carlo-800_runs-0d1117?style=for-the-badge&labelColor=161b22&color=7c3aed" />

</div>

<br/>

| | what makes it worth reading |
|---|---|
| **[DroneCtrl](https://github.com/KHALEDNOAMAN/DroneCtrl)**<br/><sub>`C++` `ESP32`</sub> | Quadcopter flight controller on a fixed **250 Hz** loop. A **4-state EKF** estimates roll, pitch and the gyro's two horizontal bias terms, treating the accelerometer as an observation of gravity and inflating its covariance as the measured magnitude departs from 1 g, so a manoeuvring airframe de-weights the update instead of reading its own acceleration as tilt. Gains come from the plant, not from guessing: 1 µs of roll command gives ≈13.3 deg/s², so ωn² = 13.3·Kp, and ωn = 6 rad/s with ζ = 0.75 fixes the values. |
| **[AutoPilot](https://github.com/KHALEDNOAMAN/AutoPilot)**<br/><sub>`C++` `ESP32` `TypeScript`</sub> | RC car controller. IR line following and ultrasonic obstacle avoidance in the firmware, PID steering, and a browser simulator that runs A\* path planning. |
| **[RoboArm](https://github.com/KHALEDNOAMAN/RoboArm)**<br/><sub>`Arduino` `TypeScript`</sub> | 5-axis arm with a gripper. Analytic inverse kinematics, smoothstep trajectories, G-code and teach mode, plus a 3D simulator. |
| **[RISC-16bit-Processor](https://github.com/KHALEDNOAMAN/RISC-16bit-Processor)**<br/><sub>`Verilog`</sub> | Single-cycle 16-bit RISC CPU, based on the fpga4student.com design: 8 registers, 9 ALU operations, load/store and branches. Testbench runs in CI with Icarus Verilog. |

<sub>Everything below is real work too, in networking, infrastructure and the web. This section is the part I would want to be asked about in an interview.</sub>

---

## About Me

```typescript
const khaled = {
    role: "Computer Engineer",
    focus: ["Embedded Systems", "Networking", "Cloud Infrastructure", "Robotics"],
    languages: ["C", "C++", "Python", "TypeScript", "Verilog", "Bash"],
    tools: ["Arduino", "ESP32", "Raspberry Pi", "STM32", "Linux"],
    currentlyLearning: "VMware, SDN & Cloud Infrastructure",
    funFact: "I debug hardware bugs with an oscilloscope at 3 AM"
};
```

---

## Tech Stack

<div align="center">

**Languages**
<br/><br/>
<img src="https://skillicons.dev/icons?i=c,cpp,python,typescript,javascript,bash&theme=dark" />
<br/><br/>

**Networking & Infrastructure**
<br/><br/>
<img src="https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white" />
<img src="https://img.shields.io/badge/VMware-607078?style=for-the-badge&logo=vmware&logoColor=white" />
<img src="https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white" />
<img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" />
<img src="https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" />
<br/><br/>

**Embedded & IoT**
<br/><br/>
<img src="https://skillicons.dev/icons?i=arduino,raspberrypi&theme=dark" />
<img src="https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white" />
<img src="https://img.shields.io/badge/PlatformIO-F5822A?style=for-the-badge&logo=platformio&logoColor=white" />
<br/><br/>

**Web & Frontend**
<br/><br/>
<img src="https://skillicons.dev/icons?i=react,nodejs,vite,tailwind,fastapi&theme=dark" />
<br/><br/>

**DevOps & Tools**
<br/><br/>
<img src="https://skillicons.dev/icons?i=docker,linux,git,github,vscode,vim&theme=dark" />
<br/>
<img src="https://img.shields.io/badge/Vercel-000?style=for-the-badge&logo=vercel&logoColor=white" />
<img src="https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white" />
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" />
<img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" />
<br/><br/>

**Databases**
<br/><br/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" />
<img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
<img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" />

</div>

---

## npm Packages

Built and tested, release to the npm registry pending.

| Package | Description | Install |
|---------|-------------|---------|
| [**pid-controller-js**](https://github.com/KHALEDNOAMAN/pid-controller-js) | PID controller with auto-tuning, cascade control & Kalman filtering. For robotics, drones, IoT. | `npm i @khalednoaman/pid-controller` |
| [**embedded-utils**](https://github.com/KHALEDNOAMAN/embedded-utils) | CRC calculators, ring buffers, state machines, protocol parsers, bit manipulation. | `npm i @khalednoaman/embedded-utils` |
| [**cli-dashboard**](https://github.com/KHALEDNOAMAN/cli-dashboard) | Beautiful terminal dashboard monitoring CPU, RAM, disk, network & Git stats. | `npx @khalednoaman/cli-dashboard` |

---

## Robotics & Control Systems

| Project | Description | Tech |
|---------|-------------|------|
| [**DroneCtrl**](https://github.com/KHALEDNOAMAN/DroneCtrl) | Quadcopter flight controller: fixed 250 Hz loop, 4-state EKF, gains derived from a plant model, 53 host tests | ![C++](https://img.shields.io/badge/-C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![ESP32](https://img.shields.io/badge/-ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white) |
| [**AutoPilot**](https://github.com/KHALEDNOAMAN/AutoPilot) | RC car controller: IR line following, ultrasonic obstacle avoidance, PID steering, A* in the browser simulator | ![C++](https://img.shields.io/badge/-C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![ESP32](https://img.shields.io/badge/-ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white) ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) |
| [**RoboArm**](https://github.com/KHALEDNOAMAN/RoboArm) | 5-axis robotic arm with gripper: inverse kinematics, smoothstep trajectories, G-code | ![C++](https://img.shields.io/badge/-C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![Arduino](https://img.shields.io/badge/-Arduino-00979D?style=flat-square&logo=arduino&logoColor=white) |
| [**VehiclePulse**](https://github.com/KHALEDNOAMAN/VehiclePulse) | OBD-II vehicle diagnostics with real-time dashboard, alerts & data logging | ![C](https://img.shields.io/badge/-C-A8B9CC?style=flat-square&logo=c&logoColor=black) ![ESP32](https://img.shields.io/badge/-ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white) |

---

## Computer Science & Engineering

| Project | Description | Tech |
|---------|-------------|------|
| [**DSA-Cpp**](https://github.com/KHALEDNOAMAN/DSA-Cpp) | Complete DSA: sorting, graphs, DP, trees, heaps, tries, sliding window, intervals | ![C++](https://img.shields.io/badge/-C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) |
| [**CPP-DesignPatterns**](https://github.com/KHALEDNOAMAN/CPP-DesignPatterns) | 23+ patterns: creational, structural, behavioral, concurrency, architectural | ![C++](https://img.shields.io/badge/-C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) |
| [**RISC-16bit-Processor**](https://github.com/KHALEDNOAMAN/RISC-16bit-Processor) | Single-cycle 16-bit RISC CPU (fpga4student.com design) with testbench in CI | ![Verilog](https://img.shields.io/badge/-Verilog-543978?style=flat-square) |
| [**Digital-Logic-Labs**](https://github.com/KHALEDNOAMAN/Digital-Logic-Labs) | ALU, FSM, CPU datapath, VGA controller, I2C, PWM, seven-segment | ![Verilog](https://img.shields.io/badge/-Verilog-543978?style=flat-square) |


---

## Networking & Infrastructure

| Project | Description | Tech |
|---------|-------------|------|
| [**NetScope**](https://github.com/KHALEDNOAMAN/NetScope) | Network monitoring & packet analysis dashboard with real-time traffic visualization and threat detection | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Scapy](https://img.shields.io/badge/-Scapy-2496ED?style=flat-square) ![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) |
| [**InfraGuard**](https://github.com/KHALEDNOAMAN/InfraGuard) | Infrastructure health monitor for VMs, containers & servers with SSH checks, alerts & dashboards | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Paramiko](https://img.shields.io/badge/-SSH-000?style=flat-square) |
| [**NetAutomate**](https://github.com/KHALEDNOAMAN/NetAutomate) | Network automation toolkit for router/switch/firewall config: VLAN provisioning, ACL management & compliance | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Netmiko](https://img.shields.io/badge/-Netmiko-0078D4?style=flat-square) ![NAPALM](https://img.shields.io/badge/-NAPALM-FF6F00?style=flat-square) |
| [**CloudNet-Sim**](https://github.com/KHALEDNOAMAN/CloudNet-Sim) | Virtual network & cloud simulator with SDN controller, firewall rules, load balancing & topology builder | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) ![NetworkX](https://img.shields.io/badge/-NetworkX-4B8BBE?style=flat-square) ![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) |

---

## Automation & DevOps

| Project | Description | Tech |
|---------|-------------|------|
| [**OpsFlow**](https://github.com/KHALEDNOAMAN/OpsFlow) | Infrastructure Operations Platform: Server Monitoring, CVE Intelligence, Backup Automation & Incident Management with n8n workflows | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) ![n8n](https://img.shields.io/badge/-n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white) |
| [**CareerFlow-AI**](https://github.com/KHALEDNOAMAN/CareerFlow-AI) | AI-Powered Career Platform with CV Analysis, Job Matching, Skill Gap Detection & Automated Workflows | ![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black) ![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![n8n](https://img.shields.io/badge/-n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) |
| [**InfraOps**](https://github.com/KHALEDNOAMAN/InfraOps) | Data Center & IT Asset Management: Rack Management, Asset Lifecycle, Capacity Planning & Change Management | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) ![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white) |
| [**NetKit**](https://github.com/KHALEDNOAMAN/NetKit) | Network Diagnostic Toolkit: WiFi Doctor, Device Discovery & Service Health Monitor in one CLI tool | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![CLI](https://img.shields.io/badge/-CLI-4EAA25?style=flat-square&logo=gnubash&logoColor=white) |
| [**DevShield**](https://github.com/KHALEDNOAMAN/DevShield) | Developer Security Toolkit: Secret Leak Prevention, Config Comparison & Git Pre-commit Hooks | ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Security](https://img.shields.io/badge/-Security-EF4444?style=flat-square&logo=shieldsdotio&logoColor=white) ![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white) |
| [**MeetCost**](https://github.com/KHALEDNOAMAN/MeetCost) | Real-time Meeting Cost Calculator: See how much your meeting costs as it happens. Beautiful PWA | ![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![PWA](https://img.shields.io/badge/-PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white) |

---

## Community & Resources

| Project | Description |
|---------|-------------|
| [**cs-interview-prep**](https://github.com/KHALEDNOAMAN/cs-interview-prep) | FAANG patterns, system design, SQL, LLD, Git questions & salary negotiation |
| [**awesome-embedded-systems**](https://github.com/KHALEDNOAMAN/awesome-embedded-systems) | Curated resources: FPGA, PCB design, safety standards & simulation tools |
| [**awesome-github-profile-readme**](https://github.com/KHALEDNOAMAN/awesome-github-profile-readme) | 19+ profile README templates: mobile, backend, AI, cloud, freelancer |
| [**developer-portfolio-template**](https://github.com/KHALEDNOAMAN/developer-portfolio-template) | React/Vite portfolio with dark theme, blog integration & deployment guides |
| [**EmbeddedSystems-Notes**](https://github.com/KHALEDNOAMAN/EmbeddedSystems-Notes) | Protocols, bootloaders, OTA updates, RTOS, secure boot & unit testing |
| [**Linux-DevTools**](https://github.com/KHALEDNOAMAN/Linux-DevTools) | Shell scripts for monitoring, Git hooks, Docker helpers & SSH management |

---

## Open Source I Learn From

| Project | Stars | What it is |
|---------|-------|-----------------|
| [**ardupilot**](https://github.com/ArduPilot/ardupilot) | 16K+ | Drone autopilot firmware |
| [**arduino-esp32**](https://github.com/espressif/arduino-esp32) | 17K+ | ESP32 Arduino core |
| [**cp-algorithms**](https://github.com/cp-algorithms/cp-algorithms) | 11K+ | Algorithms and data structures reference |
| [**MyTinySTL**](https://github.com/Alinshans/MyTinySTL) | 12K+ | Small STL implementation in C++11 |
| [**Awesome-Embedded**](https://github.com/nhivp/Awesome-Embedded) | 9K+ | Curated embedded systems resources |

---

## GitHub Stats

<div align="center">
  <img src="https://github-readme-streak-stats-eight.vercel.app/?user=KHALEDNOAMAN&theme=github-dark-blue&hide_border=true&border_radius=10&date_format=j%20M%5B%20Y%5D" width="60%" />
</div>

<br/>

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=KHALEDNOAMAN&theme=github_dark" width="90%" />
</div>

---

## Contribution Snake

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/KHALEDNOAMAN/KHALEDNOAMAN/output/github-snake-dark.svg" />
    <img alt="Snake animation" src="https://raw.githubusercontent.com/KHALEDNOAMAN/KHALEDNOAMAN/output/github-snake-dark.svg" width="100%" />
  </picture>
</div>

---

<div align="center">

### ⚡ System Status

```
KHALED@ENGINEER:~$ neofetch
─────────────────────────────
 OS      Computer Engineering
 Shell   C++ · Python · TypeScript
 Focus   Networking · Infrastructure · Robotics
 Tools   Docker · Linux · VMware · Git
 Status  [■■■■■■■■■■] Ready to build
─────────────────────────────
```

</div>

---

<div align="center">

**If you find my projects useful, consider giving them a** ⭐ **! It motivates me to build more.**

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:00d4ff,100:7c3aed&height=100&section=footer" width="100%"/>
