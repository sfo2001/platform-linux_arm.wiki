# platform-linux_arm

PlatformIO platform for Linux ARM single-board computers (Raspberry Pi, Arduino Uno Q,
Orange Pi, BeagleBone, Khadas VIM3, Radxa Rock 3A, and more).

**Main Repository**: https://github.com/sfo2001/platform-linux_arm

---

## Current Status (v1.9.0)

| Metric | Value |
|--------|-------|
| **Version** | 1.9.0 |
| **Boards** | 14 |
| **Frameworks** | 5 (lgpio, libgpiod, arduino-bridge, pigpio, wiringpi) + bare-metal |
| **Examples** | 21 |
| **CI** | Ubuntu · macOS · Windows |
| **Last Updated** | 2026-04-04 |

---

## User Documentation

### Getting Started

Detailed setup and configuration guides live in the main repository:

- **README.md** — Quick start and platform overview
- **docs/FRAMEWORKS.md** — Framework comparison and selection
- **docs/CONFIGURATION.md** — Platform configuration reference
- **docs/TROUBLESHOOTING.md** — Common issues and solutions

### Wiki Guides

- **[[Framework Selection Guide]]** — Which GPIO framework to use for Raspberry Pi and SBCs
- **[[Arduino Uno Q]]** — Arduino Uno Q board setup, arduino-bridge framework, cross-compilation
- **[[Implementation Status]]** — Current release status and phase progress

### Framework-Specific Docs (main repo)

| Framework | Setup Guide | Best For |
|-----------|-------------|----------|
| libgpiod | `docs/LIBGPIOD_SETUP.md` | Production, daemons, multi-SBC |
| lgpio | `docs/LGPIO_SETUP.md` | Raspberry Pi, multi-protocol |
| arduino-bridge | `docs/boards/arduino_uno_q.md` | Arduino Uno Q only |
| pigpio | Manual build | Legacy Pi 1-4 only |
| wiringpi | Manual build | Legacy code only |

---

## Research Archive

This wiki also contains the analysis and research conducted in November 2025 during
the v1.7→v1.8 modernization sprint. These pages are **preserved for historical context
and decision transparency** — they are not kept current.

- [[Modernization Overview]] — Research index and methodology
- [[Fork Analysis Summary]] — Comparison with community forks (updated for v1.9.0)
- [[Python Codebase Analysis]] — Security and quality audit (v1.8.0 era)
- Research Rounds: [[Round 1 Initial Assessment]] · [[Round 2 Boards Analysis]] ·
  [[Round 2 CI CD Analysis]] · [[Round 2 Cross Compilation]] · [[Round 2 Frameworks]] ·
  [[Round 3 Implementation Roadmap]]
- [[References]] — All external sources from the research period

---

## Contributing

**Contributing Guide**: https://github.com/sfo2001/platform-linux_arm/blob/develop/CONTRIBUTING.md

---

**Wiki last updated**: 2026-04-04 (v1.9.0 release)
