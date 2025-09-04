# digital-locker-verilog
Digital Locker implemented in Verilog HDL using a Finite State Machine (FSM). Unlocks with sequence 1010, includes simulation, RTL schematic, and documentation.


# 🔐 Digital Locker using Verilog

This project implements a **Digital Locker** using Verilog HDL, modeled as a **Finite State Machine (FSM)**.  
The locker verifies a fixed input sequence `(1-0-1-0)` to unlock. After **3 failed attempts**, the system enters a lockout state until reset.

---

## 📌 Features
- FSM-based sequence detector
- Unlocks with input sequence `1010`
- Tracks incorrect attempts (max 3 before lockout)
- Reset functionality
- Simulation and RTL schematic included

---

## 📂 Repository Contents
- `src/` → Verilog source code  
- `sim/` → Testbench for simulation  
- `docs/` → Report (LaTeX + PDF) with waveforms, RTL schematic, FSM diagram, and flowchart  

---

## 🛠 Tools Used
- **Verilog HDL**  
- **Xilinx Vivado / ModelSim / Icarus Verilog** (for simulation)  
- **LaTeX** (for documentation and report)  

---

## 📊 FSM States
- **Idle** – Waiting for input  
- **S1, S2, S3** – Sequence progress  
- **Unlocked** – Correct sequence detected  
- **Error** – Wrong input (attempt counter increases)  
- **Lockout** – After 3 failed attempts  

---

## 🚀 How to Run
1. Clone this repo:
   ```bash
   git clone https://github.com/your-username/digital-locker-verilog.git
   cd digital-locker-verilog
