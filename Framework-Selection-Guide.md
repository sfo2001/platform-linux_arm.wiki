# Framework Selection Guide

**Last Updated**: 2026-04-04
**Platform Version**: 1.9.0
**Decision**: Dual-framework strategy with **libgpiod** and **lgpio** as primary options; **arduino-bridge** for Arduino Uno Q

---

## Executive Summary

The platform supports **two primary frameworks** with different target use cases:

1. **libgpiod** - Universal Linux standard (all SBCs, system daemons, production)
2. **lgpio** - Raspberry Pi convenience (multi-protocol, rapid development)

Both frameworks work on all Raspberry Pi models including Pi 5. Legacy frameworks (pigpio, WiringPi) remain available but are deprecated.

---

## Quick Decision Guide

| Your Requirement | Recommended Framework | Why |
|------------------|----------------------|-----|
| Universal SBC support | **libgpiod** | Works across all Linux ARM SBCs |
| Raspberry Pi only | lgpio or libgpiod | Both work; lgpio adds multi-protocol convenience |
| System daemon/service | **libgpiod** | Kernel-enforced cleanup, predictable behavior |
| Multiple protocols (GPIO+I2C+SPI) | **lgpio** | All protocols in one library |
| Maximum portability | **libgpiod** | Official Linux kernel standard |
| Rapid prototyping | **lgpio** | Single library, simpler setup |
| Production deployment | **libgpiod** | Future-proof, official standard |
| Pi 5 with DMA timing | Neither | Use kernel interfaces; DMA not available |
| **Arduino Uno Q** | **arduino-bridge** | Only supported framework for this board |

---

## Framework Tiers

### Tier 1: Recommended for New Projects

#### libgpiod - The Universal Standard

**Best for**: Production systems, daemons, multi-SBC projects, maximum portability

**Verified Strengths**:
- Official Linux kernel GPIO library (maintained by kernel developers)
- Uses character device interface (`/dev/gpiochip*`) - kernel 4.8+
- Kernel-enforced GPIO exclusivity (prevents resource conflicts)
- Works on ANY Linux SBC (Raspberry Pi, Orange Pi, Rock Pi, BeagleBone, etc.)
- Future-proof architecture (works on all current and future Pi models)

**Important Caveats**:
- GPIO only (not I2C/SPI/PWM) - use separate libraries for other protocols
- GPIO state may revert on process exit (requires `dtparam=strict_gpiod` for persistence)
- Two API versions (v1.x and v2.x) - framework auto-detects and defines macros

**Sources**:
- [Linux Kernel GPIO Documentation](https://www.kernel.org/doc/html/latest/driver-api/gpio/)
- [Raspberry Pi GPIO Whitepaper](https://pip-assets.raspberrypi.com/categories/685-app-notes-guides-whitepapers/documents/RP-006553-WP/)
- [libgpiod Git Repository](https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/)

---

#### lgpio - Raspberry Pi Convenience

**Best for**: Raspberry Pi projects needing multiple protocols, rapid development

**Verified Strengths**:
- Multi-protocol support: GPIO, I2C, SPI, PWM, UART in one library
- Works on ALL Raspberry Pi models (1-5)
- GPIO state persists after process exit by default
- Created by Joan (pigpio's author) as modern successor
- Good documentation and active community

**Important Caveats**:
- Raspberry Pi focused (less documented for other SBCs)
- Uses threads for callbacks/alerts (may cause shutdown delays in some contexts)
- No kernel-enforced GPIO exclusivity (user must manage conflicts)

**Sources**:
- [lgpio Documentation](http://abyz.me.uk/lg/lgpio.html)
- [Ubuntu manpages - lgpio](https://manpages.ubuntu.com/manpages/jammy/man3/lgpio.3.html)

---

---

#### arduino-bridge — Arduino Uno Q Only

**Best for**: Arduino Uno Q projects (not applicable to Raspberry Pi or other SBCs)

**How it works**: MsgPack-RPC client over the `arduino-router` Unix socket
(`/var/run/arduino-router.sock`). Calls methods registered by MCU firmware on the
STM32U585 via `Bridge.provide()`.

**Important**: Not a generic GPIO framework. The arduino-router defines no method names —
they are free-form strings agreed between MCU sketch and Linux client.

**Status**: Community testing — not validated on physical hardware by maintainer.

**See**: [[Arduino Uno Q]] for full setup guide.

---

### Tier 2: Legacy Support Only

#### pigpio - DEPRECATED

**Status**: Keep for legacy code on Pi 1-4 only

**Critical Issue**: Does NOT work on Raspberry Pi 5 and never will.

> *"pigpio does not work on the Pi 5, I do not think it can be made to work. lgpio will work."*
> — Joan (pigpio author), [Raspberry Pi Forums](https://forums.raspberrypi.com/viewtopic.php?t=373963)

**When to use**: Existing Pi 1-4 projects that cannot be migrated immediately.

**Migration path**: Migrate to **lgpio** (same author, similar API).

---

#### WiringPi - NOT RECOMMENDED

**Status**: Maintenance only, avoid for new projects

**Issues**:
- Deprecated since 2019 (original author discontinued)
- GC2 fork provides incomplete Pi 5 support (GCLK broken)
- No cross-compilation support
- Bypasses kernel GPIO management (can cause conflicts)
- Confusing pin numbering (WiringPi/BCM/Physical)

**When to use**: Legacy code that cannot be migrated.

**Migration path**: Migrate to **libgpiod** (official standard).

---

## Comparison Matrix

| Feature | libgpiod | lgpio | pigpio | WiringPi | arduino-bridge |
|---------|----------|-------|--------|----------|----------------|
| **Raspberry Pi 5** | Yes | Yes | No | Partial | No |
| **All Pi models** | Yes | Yes | Pi 1-4 only | Pi 1-5 (limited) | No |
| **Other SBCs** | Yes | Limited | No | No | No |
| **Arduino Uno Q** | No | No | No | No | **Only** |
| **GPIO** | Yes | Yes | Yes | Yes | Via MCU RPC |
| **I2C** | No | Yes | Yes | Yes | Via MCU RPC |
| **SPI** | No | Yes | Yes | Yes | Via MCU RPC |
| **PWM** | No | Yes | Yes | Yes | Via MCU RPC |
| **Cross-compilation** | Yes | Yes | Yes | No | Yes (AArch64) |
| **Kernel-enforced exclusivity** | Yes | No | No | No | N/A |
| **State persistence** | Config needed | Yes | Yes | Yes | N/A |
| **Actively maintained** | Yes (kernel) | Yes | No | Minimal (GC2) | Yes |

---

## Migration Recommendations

### From WiringPi to libgpiod

**Reason**: WiringPi is deprecated; libgpiod is the official kernel standard.

**Benefits**:
- Future-proof (all current and future Pi models)
- Cross-compilation support
- Official Linux standard
- Kernel-enforced GPIO exclusivity

**Trade-offs**:
- API rewrite required
- GPIO only (need separate libraries for I2C/SPI/PWM)
- State persistence requires `dtparam=strict_gpiod`

### From pigpio to lgpio

**Reason**: pigpio doesn't work on Pi 5; lgpio is the successor by the same author.

**Benefits**:
- Pi 5 support
- Similar feature set and API style
- Maintained by original pigpio author

**Trade-offs**:
- No DMA-timed PWM (pigpio's unique feature)
- API rewrite required
- Different threading model

### From lgpio to libgpiod

**Reason**: Need to support boards beyond Raspberry Pi.

**Benefits**:
- Works on all Linux ARM SBCs
- Official kernel standard
- Kernel-enforced exclusivity

**Trade-offs**:
- GPIO only (need separate libraries for I2C/SPI/PWM)
- State persistence configuration needed

---

## Examples in This Platform

### libgpiod Examples
- `examples/libgpiod-blink/` - LED blink (v1 API)
- `examples/libgpiod-blink-v2/` - LED blink (v2 API)
- `examples/libgpiod-button/` - Button input with events

### lgpio Examples
- `examples/lgpio-blink/` - LED blink
- `examples/lgpio-pwm-fade/` - Software PWM LED fade
- `examples/lgpio-pwm-servo/` - Servo motor control
- `examples/lgpio-i2c-sensor/` - I2C sensor reading (BME280)
- `examples/lgpio-spi-adc/` - SPI ADC reading (MCP3008)

### Legacy Examples
- `examples/pigpio-blink/` - pigpio LED blink (Pi 1-4 only)
- `examples/wiringpi-blink/` - WiringPi LED blink (native only)

### Arduino Uno Q Examples
- `examples/arduino-uno-q-hello/` - bare-metal AArch64 hello-world
- `examples/arduino-bridge-blink/` - GPIO blink via MsgPack-RPC with MCU companion sketch

---

## Fact-Checked Claims

### Verified Claims

| Claim | Verification | Source |
|-------|-------------|--------|
| libgpiod is official Linux standard | Verified | Kernel docs |
| Kernel-enforced GPIO exclusivity | Verified | Raspberry Pi whitepaper |
| libgpiod works on all SBCs | Verified | Community reports |
| pigpio doesn't work on Pi 5 | Verified | Author statement |
| lgpio supports all Pi models | Verified | Author documentation |

### Nuanced Claims

| Claim | Reality | Notes |
|-------|---------|-------|
| "libgpiod has zero threads" | Not documented | More accurate: "uses direct ioctl() calls" |
| "lgpio spawns 3-7 threads" | Anecdotal | Docs mention threading; specific number unverified |
| "Better for systemd daemons" | Likely true | Based on anecdotal shutdown delay reports |

---

## Documentation

For setup and usage instructions, see the main repository documentation:

- `docs/FRAMEWORKS.md` - Framework comparison and overview
- `docs/LGPIO_SETUP.md` - lgpio cross-compilation guide
- `docs/LIBGPIOD_SETUP.md` - libgpiod setup guide

---

## References

### Primary Sources

1. [Linux Kernel GPIO Documentation](https://www.kernel.org/doc/html/latest/driver-api/gpio/)
2. [Raspberry Pi GPIO Whitepaper](https://pip-assets.raspberrypi.com/categories/685-app-notes-guides-whitepapers/documents/RP-006553-WP/)
3. [libgpiod Git Repository](https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/)
4. [lgpio Documentation](http://abyz.me.uk/lg/lgpio.html)
5. [Raspberry Pi Forums - GPIO Library Discussion](https://forums.raspberrypi.com/viewtopic.php?t=373963)

### Community Resources

- [Libre Computer Hub - libgpiod Tutorial](https://hub.libre.computer/t/how-to-use-libgpiod-on-libre-computer-boards/73)
- [EmbeddedPi - Migrating to libgpiod](https://www.embeddedpi.com/documentation/gpio-interfaces/libgpiod-guide)

---

**See Also**: [[Round 2 Frameworks]] for the original research analysis
