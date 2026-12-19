<h1 align="center">Saahas Parasa</h1>

<p align="center">
  <b>ECE @ Carnegie Mellon University</b> · FPGA &amp; digital design · low-latency hardware
</p>

<p align="center">
  <a href="https://saahasparasa.com"><img src="https://img.shields.io/badge/Website-saahasparasa.com-0A0A0A?style=flat-square" alt="Website"></a>
  <a href="https://linkedin.com/in/saahasp"><img src="https://img.shields.io/badge/LinkedIn-saahasp-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:saahasparasa@gmail.com"><img src="https://img.shields.io/badge/Email-saahasparasa%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

### ⚡ Featured: [VisualizeFPGA](https://github.com/saahasp/VisualizeFPGA) · [Live demo](https://saahasp.github.io/VisualizeFPGA/)

**SystemVerilog → synthesis → place-and-route → simulation, all in the browser. Nothing to install.**

Write or upload SystemVerilog and watch it become gates, then logic cells placed and routed on a real FPGA (Lattice iCE40-HX1K, 1,280 logic cells), with live simulation.

- Compiled **Yosys** and **nextpnr** to **WebAssembly**, so the full open-source FPGA toolchain runs client-side
- Cut the place-and-route chip database by **92%** (233 MB → 17.9 MB), with a one-time download of about **24 MB gzipped** that's cached after first load
- Reports **max clock frequency** and highlights the **critical path** on both the routed chip and the gate diagram
- Gate-level simulator with clock stepping and waveforms at **< 0.2 ms per input change** on a 1,534-gate design
- Gate-level and post-route simulators checked against each other over **300 seeded random actions per example design**, in a **297-test** suite
- Built-in testbench language (`set` / `step` / `check`) whose failing checks jump the waveform to the exact cycle
- Moved graph layout into a Web Worker, so a 1,534-gate multiplier renders in **0.76 s** instead of crashing

`TypeScript` `React` `WebAssembly` `Yosys` `nextpnr` `SystemVerilog`

---

### 🔧 Other work

| Project | What it is | Stack |
|---|---|---|
| **FPGA Breakout** | Playable Breakout in hardware: FSM + datapath for gameplay, collisions, lives, and win/loss, with 800×600 VGA output from a 40 MHz pixel clock | SystemVerilog, Vivado |
| **FPGA Battleship Scoring** | Hierarchical combinational RTL that scores single and 3×3 area shots on a 10×10 board and drives LEDs and seven-segment displays | SystemVerilog, Vivado |
| **Systems Programming in C** (18-213) | 64-bit `malloc` (73.2% peak utilization at 12,043 Kops/s), a multithreaded caching HTTP proxy, a Unix shell with job control, and cache-blocked matrix transpose | C, pthreads, x86-64, GDB |
| **Better Slack** (17-214) | Horizontally scaled chat backend: 2.04× throughput from 1 → 4 replicas, transactional-outbox notifications that survive a replica failure, CI/CD to AWS | Python, FastAPI, PostgreSQL, Docker, AWS |
| **JARVIS** | Native macOS productivity app that combines Google Tasks, Google Calendar, Canvas, and Apple Reminders, with a durable offline write queue and 185 tests | Swift 6.2, SwiftUI, SQLite |

<sub>Course repos and JARVIS are private (course policy and personal use). I'm happy to walk through them in an interview.</sub>

---

### 🧰 Toolbox

**Hardware & digital design**
<br>
<img src="https://img.shields.io/badge/SystemVerilog-1f425f?style=flat-square" alt="SystemVerilog">
<img src="https://img.shields.io/badge/Vivado-E01F27?style=flat-square&logo=amd&logoColor=white" alt="Vivado">
<img src="https://img.shields.io/badge/Yosys-333333?style=flat-square" alt="Yosys">
<img src="https://img.shields.io/badge/nextpnr-333333?style=flat-square" alt="nextpnr">
<img src="https://img.shields.io/badge/Lattice_iCE40-5C2D91?style=flat-square" alt="Lattice iCE40">

RTL design · FSM/datapath design · synthesis · place-and-route · static timing analysis · gate-level simulation

**Languages**
<br>
<img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C">
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift">
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java">

**Systems & tooling**
<br>
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
<img src="https://img.shields.io/badge/GDB-A42E2B?style=flat-square" alt="GDB">
<img src="https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white" alt="WebAssembly">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
