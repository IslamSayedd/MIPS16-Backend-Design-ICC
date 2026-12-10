# 🧠 MIPS16-Backend-Design-ICC

**Physical (back-end) design of a MIPS16 processor with Synopsys IC Compiler (ICC): from a synthesized netlist to a complete chip layout.**

> Course project: *Project 2, Back-End Design* (team of 3)

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Design Targets](#-design-targets)
- [Back-End Flow](#-back-end-flow)
- [Results](#-results)
- [Repository Structure](#-repository-structure)
- [How to Run](#-how-to-run)
- [Optimization Notes](#-optimization-notes)
- [Team](#-team)

---

## 🔍 Overview

This project applies the complete back-end (physical design) flow to a provided **MIPS16** processor design using **Synopsys IC Compiler (ICC)**. Starting from the reference flow script, each step is tuned and optimized to reach a final layout that meets the area, timing and DRC targets below.

The work covers design setup, floorplanning, power planning, placement, clock tree synthesis, routing, post-route optimization and physical verification.

---

## 🎯 Design Targets

| Metric | Requirement |
|--------|-------------|
| Area | ≤ 100,000 µm² |
| DRC | Clean report |
| Frequency | ≥ 400 MHz |
| Timing | Clean setup and hold reports |
| Bonus | Minimize the area-delay product (area / frequency) |

---

## 🔁 Back-End Flow

| # | Step | What it does |
|---|------|--------------|
| 1 | **Design setup** | Create the design library, import the gate-level netlist, constraints (SDC) and technology files |
| 2 | **Floorplanning** | Define core size, aspect ratio, utilization and I/O placement |
| 3 | **Power planning** | Build the power rings and straps, and connect the standard-cell rails |
| 4 | **Placement** | Place standard cells, then optimize for timing, congestion and area |
| 5 | **Clock Tree Synthesis (CTS)** | Build the clock tree and balance skew |
| 6 | **Routing** | Global and detailed routing, followed by post-route optimization |
| 7 | **Chip finishing** | Filler cells, metal fill and final cleanup |
| 8 | **Verification** | DRC, LVS and setup/hold timing checks |

*Edit this table to match the exact steps in your script.*

---

## 📊 Results

*Fill in with your final numbers after the last run.*

| Metric | Target | Achieved |
|--------|--------|----------|
| Core / chip area (µm²) | ≤ 100,000 | |
| Utilization (%) | n/a | |
| Clock period (ns) / frequency (MHz) | ≥ 400 MHz | |
| Setup WNS / TNS (ns) | ≥ 0 | |
| Hold WNS / TNS (ns) | ≥ 0 | |
| DRC violations | 0 | |
| Total power (mW) | n/a | |
| Area-delay product (area / frequency) | lower is better | |

### Final layout

*Add a screenshot here, for example:*

```markdown
![Final layout](docs/images/final_layout.png)
```

---

## 📂 Repository Structure

*Adjust to match your upload.*

```
.
├── README.md
├── docs/
│   ├── Gxx_project2.pdf        # Project report
│   └── images/                 # Layout and report screenshots
├── scripts/
│   ├── reference/              # Provided reference flow script
│   └── final/                  # Your optimized scripts, one per step if possible
├── reports/
│   ├── timing/                 # Setup / hold reports
│   ├── area/                   # Area and utilization reports
│   ├── power/                  # Power reports
│   ├── drc/                    # DRC / LVS reports
│   └── cts/                    # Clock tree reports
└── netlist/                    # Input netlist and constraints, if you may share them
```

---

## 🚀 How to Run

### Prerequisites

- Synopsys IC Compiler (ICC) on the course VM
- The provided MIPS16 reference flow (`ref_flow_before`)

### Steps

```bash
# 1. Copy the reference flow into your working directory
cp -r /home/ahesham/ref_flow_before ./work
cd work

# 2. Run your optimized script (replace with your script name)
icc_shell -f scripts/final/run_flow.tcl | tee run.log
```

Reports are written to `reports/`. Check them against the targets above.

---

## 🛠 Optimization Notes

*Summarize what you changed from the reference flow and why. Suggested points:*

- Utilization and aspect-ratio choices in floorplanning
- Power ring and strap sizing
- Placement and congestion optimization settings
- CTS settings (skew target, buffer and inverter selection)
- Post-route optimization for setup/hold fixing
- What reduced area, and what pushed frequency past 400 MHz
- The final area-delay product compared with the reference run

---

## 👥 Team

| Name | Email |
|------|-------|
| *Member 1* | *email* |
| *Member 2* | *email* |
| *Member 3* | *email* |

**Department:** *Your department / university*

---

## 📜 License

Developed for educational purposes. Add a license before making the repository public.
