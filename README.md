# MimosaOS

> **Guidance Control Computer (G.C.C)** — A lightweight, science-oriented Debian-based Linux distribution for Single-Board Computers (SBCs), inspired by NASA's Apollo Guidance Computer (AGC).

MimosaOS is built to turn compact ARM boards into self-sufficient field computers for **control, data harvesting, telemetry analysis, and experimental instrumentation**. Rather than mimicking the raw constraints of the original AGC, it pairs a familiar Debian rootfs with a clean Terminal User Interface (TUI) for readable inspection and live control.

---

## Overview & First Release

* **Target Architecture:** ARM (validated first on **Allwinner H618**)
* **Reference Hardware:** **Orange Pi Zero 3** (designed for lightweight field work, not 16 GiB workstation workloads)
* **Compatible SBC Families:** Raspberry Pi, Orange Pi, NanoPi / Nano-class boards, and similar Linux-capable SBCs
* **Core Focus:** Lightness, flexibility, deterministic-friendly workflows, and human-readable terminal tooling

---

## Why MimosaOS Instead of a Microcontroller?

Microcontrollers like the ESP32 are great at dedicated, low-power I/O, but they often hit a wall once a mission grows beyond fixed firmware loops.

| Aspect | Microcontroller (e.g., ESP32) | MimosaOS on an SBC (e.g., Orange Pi Zero 3) |
| :--- | :--- | :--- |
| **Workflow** | Flash once and let the loop run | Reconfigure, import profiles, inspect, and iterate on-device |
| **Compute** | Tightly constrained math & buffers | Richer calculations, parsing, and telemetry post-processing |
| **Operator UX** | Serial logs / external tooling | Native TUI dashboards, live streams, and structured files |
| **Flexibility** | Hardware/firmware-bound | Full Linux userland + custom domain tooling |

---

## Where to Use MimosaOS

* **Scientific experiments:** Automated logging, sensor sweeps, and repeatable data harvesting.
* **Vehicular & flight-adjacent testbeds:** Ground/bench control, telemetry supervision, and non-safety-certified prototyping for rockets, aircraft, cars, or vessels.
* **Supervised control systems:** Lab benches, test rigs, and operator-in-the-loop hardware checks.

---

## Project Status & Next Milestones

This document serves as the initial bring-up manual for **MimosaOS v1** on the G.C.C. hardware target. Upcoming work focuses on:

* Formalizing hardware pin maps and TUI control/stream workflows (`msh_ctrl` / `msh_data` style tooling).
* Adding persistent session export (CSV / JSONL) and storage conventions.
* Evolving configuration into a dedicated `.mimo` mission/acquisition DSL.
