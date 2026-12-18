# Michael Shepard

**Computer Science @ University of Michigan, Minor in Electrical Engineering**
Computer architecture · Systems programming · Algorithms

<!-- Fill in and uncomment:
**Graduating [Month Year]. Looking for [internship / full-time] roles in [CPU design, embedded, systems software].**
-->

[Email](mailto:michshep@umich.edu) · [LinkedIn](https://www.linkedin.com/in/michael-shepard-356288233/)

![Logo](https://github.com/user-attachments/assets/ade5a0b4-abdb-447c-a547-4a4082701272)

I like working close to the hardware. Right now I'm designing a fault-tolerant RISC-V CPU for space. Before that I built a Game Boy Advance engine in C, along with the asset tools it needed, and worked on solar radio burst research.

---

## Current Project

### VanAllen-RV: Radiation-Tolerant RISC-V CPU
`SystemVerilog` `RISC-V` `RTL Design` · *In progress*

A RISC-V processor designed for high-radiation space environments, where particle strikes can flip bits in memory and logic.

- **Error-correcting codes (ECC)** to detect and correct corrupted stored data
- **Triple modular redundancy (TMR)**, which triplicates logic and takes a majority vote so a single fault is outvoted
- **Custom hardware accelerators** to offload specialized work from the main core

<!-- Add as you have them: repo link, ISA (e.g. RV32IM), pipeline design, what the accelerators compute, test results -->

---

## Selected Projects

### [pix2gba: Game Boy Advance Asset Converter](https://github.com/MichShep/pix2gba)
`Python` `CLI` `TOML`

A command-line tool that turns PNGs into Game Boy Advance tiles, palettes, and C headers with one command.

- Packs 4bpp and 8bpp tiles, with tile deduplication and LZ77 compression the GBA BIOS can decompress
- Skips unchanged assets using content-hash caching, so it can run on every build
- Supplies the graphics assets for my GBA engine, Resonant

### Resonant: Game Boy Advance Engine & RPG
`C` `Python` `Embedded`

A custom game engine and RPG written from the ground up in C for the Game Boy Advance.

- Wrote the low-level graphics layer: VRAM and sprite memory management, tile streaming, and animation sequencing
- Built modular battle and overworld systems on top of it
- About 50 source files across more than 20 subsystems

### [Approximate Distance Oracle Simulator](https://github.com/MichShep/ADO_Simulator)
`C++` `SDL2` `Graph Algorithms`

An interactive implementation of the Thorup–Zwick (2005) distance oracle, which trades a bounded amount of accuracy for much less storage than keeping every shortest path.

- Estimates are guaranteed to be at most (2k − 1) times the true distance, with k set by the user
- Visualizes sampled nodes, pivots, and the path behind each estimate
- [Watch the demo](https://www.youtube.com/watch?v=JlZZQdGzeSo)

---

## Research

### [Solar Radio Burst Detection, SUNRISE Project](https://github.com/Kasper-Heliophysics-MDP/SolarBurstGAN)
`Python` `Signal Processing` · *Completed*

Team research on finding and classifying solar radio bursts in historical data from the Helios spacecraft.

- Implemented signal processing routines to identify candidate bursts
- Designed automated classification workflows for large datasets
- Built visualization tools and integrated them into the SUNRISE pipeline

---

## Skills

| | |
|---|---|
| **Languages** | C, C++, Python, SystemVerilog, Java, JavaScript, C# |
| **Hardware** | RTL design, computer architecture, RISC-V, logic design, fault tolerance (ECC, TMR) |
| **Software** | Systems programming, embedded development, algorithm design, signal processing |
| **Tools** | Git, Linux, NumPy, SciPy, SDL2, Unity, LaTeX |
| **Familiar with** | Haskell, Bash, MATLAB |

## Relevant Coursework

**Hardware:** Computer Architecture (EECS 470), Computer Organization (EECS 370), Logic Design (EECS 270), Electronic Circuits (EECS 215)

**Theory:** Advanced Algorithms (EECS 477), Advanced Data Structures (EECS 498), Computability and Complexity (EECS 498), Graph Theory (EECS 598)

---

<sub>Also built: **Insane Space Survival**, a Unity/C# survival game prototype with procedurally generated ships and event-driven ship systems.</sub>
