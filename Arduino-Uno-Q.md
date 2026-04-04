# Arduino Uno Q

**Board**: `arduino_uno_q` · **Framework**: `arduino-bridge` · **Platform version**: 1.9.0

> ⚠️ **Community Testing Notice** — No Arduino Uno Q hardware is available to the maintainer.
> This port has not been validated on physical hardware. Build targets pass CI, but runtime
> correctness (GPIO method names, MsgPack-RPC framing, arduino-router protocol compatibility)
> requires community validation. Please open an issue with test results.
>
> See `docs/boards/arduino_uno_q.md` in the main repository for the full list of open
> hardware validation TODOs.

---

## Hardware Overview

The Arduino Uno Q is a dual-chip board in the standard Arduino Uno form factor:

| Chip | Role | Architecture |
|------|------|-------------|
| Qualcomm QRB2210 (Dragonwing) | MPU — runs your PlatformIO Linux application | 4× Cortex-A53 @ 2.0 GHz, AArch64, Debian |
| STMicroelectronics STM32U585 | MCU — owns all Arduino header pins | Cortex-M33, Zephyr RTOS |

**QRB2210 specs:** 2–4 GB LPDDR4 · 16 GB eMMC · Wi-Fi 5 · Bluetooth 5.1 · USB-C

---

## Why Standard GPIO Frameworks Don't Work Here

lgpio, libgpiod, pigpio, and WiringPi all issue `ioctl()` calls to Linux kernel GPIO
character devices (`/dev/gpiochip*`). On the Arduino Uno Q, **all Arduino header pins
(D0–D13, A0–A5) are owned by the STM32U585 MCU** — there are no `/dev/gpiochip*` entries
for them on the Linux side. Using any of those frameworks will fail at runtime.

GPIO access from Linux requires the **arduino-router** daemon and the **arduino-bridge**
framework.

---

## Architecture: How arduino-bridge Works

```
Your PlatformIO app (C++)
        │
        │  ArduinoBridge::call("gpio/write", {13, 1})
        ▼
ArduinoBridge library  ──  MsgPack-RPC  ──▶  arduino-router daemon
                                                      │
                                             /var/run/arduino-router.sock
                                                      │
                                              STM32U585 MCU firmware
                                                      │
                                             Bridge.provide("gpio/write", cb)
                                                      │
                                                  GPIO pin 13
```

The bridge has **no predefined GPIO method names**. MCU firmware registers arbitrary methods
via `Bridge.provide("name", cb)`. Linux C++ calls them via `Bridge.call("name", params)`.
Method names like `gpio/write` are conventions — confirm them with your MCU sketch.

---

## Quick Start

### 1. Prerequisites

**On the build machine** (cross-compilation):
```bash
sudo apt install gcc-aarch64-linux-gnu g++-aarch64-linux-gnu cmake
sudo apt install libmsgpack-cxx-dev
CROSS_PREFIX=aarch64-linux-gnu- ./scripts/setup-mraa-cross.sh
```

**On macOS** (Homebrew):
```bash
brew tap messense/macos-cross-toolchains
brew install aarch64-unknown-linux-gnu cmake
brew install msgpack-cxx
CROSS_PREFIX=aarch64-unknown-linux-gnu- \
INSTALL_DIR=$HOME/.local/aarch64-linux-gnu \
./scripts/setup-mraa-cross.sh
```

`setup-mraa-cross.sh` cross-compiles MRAA v2.2.0 for AArch64 and installs headers/library
to `~/.local/aarch64-linux-gnu/`.

### 2. Runtime: verify arduino-router on the board

```bash
systemctl status arduino-router
# Should show: active (running)
```

If not installed:
```bash
sudo apt install ./arduino-router_0.8.0-1_arm64.deb
```

### 3. platformio.ini

```ini
[env:arduino_uno_q]
platform = linux_arm
board = arduino_uno_q
framework = arduino-bridge

; Deploy via SCP
upload_protocol = scp
upload_port = user@arduino-uno-q.local:/home/user/myapp
upload_run_after = true
```

### 4. src/main.cpp skeleton

```cpp
#include <ArduinoBridge.h>

int main() {
    ArduinoBridge bridge;
    if (!bridge.connect("/var/run/arduino-router.sock")) {
        return 1;
    }

    // Call a method registered by MCU firmware via Bridge.provide()
    // Method names are defined by your MCU sketch — confirm before use
    bridge.call("gpio/mode",  {13, 1});   // OUTPUT
    bridge.call("gpio/write", {13, 1});   // HIGH
    bridge.disconnect();
    return 0;
}
```

---

## Examples in This Platform

| Example | Description |
|---------|-------------|
| `examples/arduino-uno-q-hello` | Bare-metal AArch64 hello-world (no MCU communication) |
| `examples/arduino-bridge-blink` | GPIO blink via MsgPack-RPC with STM32 companion sketch |

The `arduino-bridge-blink` example includes `mcu_companion/ArduinoUnoQ_MraaCompanion.ino` —
the MCU-side sketch that registers GPIO methods. Flash it to the STM32U585 before running
the Linux side.

---

## MCU Companion Sketch (STM32U585)

The companion sketch runs on the STM32U585 and registers RPC methods that the Linux side
can call. The GPIO method names used in the example (`gpio/mode`, `gpio/write`, `gpio/read`)
are **unverified conventions** — check `arduino-router` documentation and adjust as needed.

---

## Cross-Compilation Setup Reference

`scripts/setup-mraa-cross.sh` builds MRAA v2.2.0 from source with:
- SHA-pinned source (`7786c7ded5c9ce7773890d0e3dc27632898fc6b1` for v2.2.0)
- `-fcommon` flag (required for GCC 10+ compatibility with MRAA v2.2.0 tentative globals)
- `-DCMAKE_POLICY_VERSION_MINIMUM=3.5` (required for CMake 4.x on macOS)
- Installs to `$HOME/.local/aarch64-linux-gnu/` by default

---

## References

- **Board docs**: `docs/boards/arduino_uno_q.md` (full hardware spec, pin mapping, validation TODOs)
- **Framework builder**: `builder/frameworks/arduino_bridge.py`
- **Library**: `framework-arduino-bridge/ArduinoBridge.h`, `ArduinoBridgeImpl.cpp`
- **arduino-router**: https://github.com/arduino/arduino-router
- **MRAA**: https://github.com/eclipse/mraa
- **Arduino Uno Q product page**: https://docs.arduino.cc/hardware/uno-q/
