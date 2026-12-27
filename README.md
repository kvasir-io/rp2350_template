# RP2350 Template

A template project for RP2350 firmware with the [Kvasir SDK](https://github.com/kvasir-io/Kvasir_SDK), a C++26 framework
in which pins, clocks and drivers are types that the compiler checks. As it is, it blinks the LED on GPIO25 and logs
every change. Build and flash it first; then make it yours ([Your Next Steps](#your-next-steps)).

<!-- toc -->

- [What the Program Is Made Of](#what-the-program-is-made-of)
- [Setup Options](#setup-options)
- [Option 1: VSCode Dev Container (Easiest)](#option-1-vscode-dev-container-easiest)
  * [Prerequisites](#prerequisites)
  * [Steps](#steps)
  * [What's Included](#whats-included)
- [Option 2: Docker Development (Manual)](#option-2-docker-development-manual)
  * [Prerequisites](#prerequisites-1)
  * [Steps](#steps-1)
  * [Docker Commands](#docker-commands)
- [Option 3: Native Development (Without Docker)](#option-3-native-development-without-docker)
  * [Prerequisites](#prerequisites-2)
  * [Steps](#steps-2)
  * [Without SEGGER's Software](#without-seggers-software)
- [Build Output](#build-output)
- [Flashing/Debugging with Docker](#flashingdebugging-with-docker)
  * [Prerequisites](#prerequisites-3)
  * [Quick Setup](#quick-setup)
  * [Custom Network Setup](#custom-network-setup)
  * [Notes](#notes)
- [Alternative Flashing Method: Picotool & UF2](#alternative-flashing-method-picotool--uf2)
  * [Using BOOTSEL Mode (No Debug Probe Required)](#using-bootsel-mode-no-debug-probe-required)
  * [Using Picotool (Direct Upload)](#using-picotool-direct-upload)
- [Your Next Steps](#your-next-steps)
- [CI/CD](#cicd)
- [Make Targets Reference](#make-targets-reference)
  * [Build Targets](#build-targets)
  * [Flash Targets](#flash-targets)
  * [Log Targets](#log-targets)
- [License](#license)

<!-- tocstop -->

## What the Program Is Made Of

| File | Holds |
|------|-------|
| `src/HWConfig.hpp` | the pins, and what the program drives itself (`PinConfig`) |
| `src/HWConfigCommon.hpp` | the crystal and the clock tree |
| `src/kvasir_config.hpp` | the core clock, the log and its clock; every file that logs reads it first |
| `src/ApplicationConfig.hpp` | the **Startup list**: everything that has to be brought up |
| `src/main.cpp` | `main()`, and the line that turns the Startup list into the firmware |

- **Startup**: a driver works once it is in the list `Kvasir::Startup::Startup<...>`. The reset handler, the init sequence
  and the vector table are made from it at compile time. A pin or a DMA channel that two
  drivers claim, or one that nothing in the list provides, does not compile.
- **`turn()`**: `main()` is a loop that never waits. What needs a turn of it has a `turn()`;
  `Startup::run<Kvasir::Hook::MainLoop>()` calls those of the entries in the list that ask for it.
- **The log**: `UC_LOG_D`, `_I`, `_W` and `_E` send only the values, over the debug probe. The text stays on the PC, where
  `uc_log_printer` puts the two together. So the log needs a debug probe (a J-Link or a Kvasir debug probe), and the
  printer of the very build that is on the board (`make log_debug` for `make flash_debug`).
- **The crash report**: `Kvasir::Runtime::Standard` is in the list. A failed assertion, a fault or a stack overflow is
  recorded in RAM and the chip restarts; the first log lines after that say how the previous run ended.

---

## Setup Options

You can set up this project in three ways: [using VSCode Dev Containers](#option-1-vscode-dev-container-easiest) (easiest), [Docker with manual setup](#option-2-docker-development-manual), or [native development](#option-3-native-development-without-docker).

---

## Option 1: VSCode Dev Container (Easiest)

This is the recommended approach for the fastest and easiest setup. VSCode will automatically configure everything for you.

### Prerequisites

- **VSCode** with the **Dev Containers** extension installed
- **Docker** installed on your system

**Note:** For flashing and debugging, see the [Flashing/Debugging with Docker](#flashingdebugging-with-docker) section below.

### Steps

1. **Open the project in VSCode:**

2. **Reopen in container:**
   - VSCode will detect the dev container configuration
   - Click the "Reopen in Container" button when prompted
   - Or press `F1` → `Dev Containers: Reopen in Container`

3. **Wait for setup** (1-2 minutes on first run):
   - VSCode pulls the Docker image
   - Installs required extensions
   - Configures the build environment

4. **Start developing:**
   - All tools are ready (Clang, CMake, debugger)
   - JLinkRemoteServer is automatically started on your host
   - Build with `Ctrl+Shift+P` → `Tasks: Run Build Task`
   - Flash and debug with `F5`
   - Or use make targets from the terminal (see [Make Targets Reference](#make-targets-reference))

That's it! Everything is pre-configured.

### What's Included

- Clang compiler toolchain
- CMake build system
- VSCode extensions (clangd, cortex-debug)
- Pre-configured build and debug tasks

### Updating the Dev Container Image

VSCode does not automatically pull new image versions. To update:

1. Pull the latest image: `docker pull docker.io/kvasirio/rp2350:latest`
2. Press `F1` → `Dev Containers: Rebuild Container`

---

## Option 2: Docker Development (Manual)

This setup uses Docker to provide a pre-configured build environment with all dependencies included.

### Prerequisites

- Docker installed on your system

**Note:** For flashing and debugging, see the [Flashing/Debugging with Docker](#flashingdebugging-with-docker) section below.

### Steps

1. **Start the Docker container:**

   ```bash
   ./scripts/container.sh start
   ```

2. **Attach to the container:**

   ```bash
   ./scripts/container.sh attach
   ```

3. **Build your project from the command line:**

   ```bash
   cd /workspace/project
   ./scripts/build.sh
   ```

   This configures CMake and builds all configurations. After running `build.sh`, you can use make targets for individual operations:

   ```bash
   cd /workspace/project/docker_build

   # Build debug configuration
   make debug

   # Flash debug firmware
   make flash_debug

   # View the log
   make log_debug
   ```

   See the **Make Targets Reference** section at the end for all available build configurations.

### Docker Commands

```bash
# Start container
./scripts/container.sh start

# Attach to running container (from terminal)
./scripts/container.sh attach

# Stop container
./scripts/container.sh stop
```

**Windows users (PowerShell):** Use `.\scripts\container.ps1` instead:

```powershell
# Start container
.\scripts\container.ps1 start

# Attach to running container
.\scripts\container.ps1 attach

# Stop container
.\scripts\container.ps1 stop
```

---

## Option 3: Native Development (Without Docker)

This setup requires manual installation of dependencies but gives you full control.

### Prerequisites

- **The latest Clang**
- **lld (llvm linker)**
- **CMake 3.28+**
- **Git**
- **Python 3**
- For a J-Link: [SEGGER J-Link Software](https://www.segger.com/downloads/jlink/). Everything else works without it, see
  [Without SEGGER's Software](#without-seggers-software)

### Steps

1. **Clone the required Kvasir repositories:**

   ```bash
   # Create a directory for Kvasir dependencies
   mkdir ~/kvasir_deps
   cd ~/kvasir_deps

   # Clone Kvasir SDK (recursively)
   git clone --recursive https://github.com/kvasir-io/Kvasir_SDK

   # Clone chip support
   git clone --recursive https://github.com/kvasir-io/chip_rp2350

   # Clone device definitions
   git clone --recursive https://github.com/kvasir-io/kvasir_devices
   ```

2. **Configure the project:**

   ```bash
   # Navigate back to your project directory
   cd ~/rp2350_template

   # Create build directory
   mkdir build
   cd build

   # Configure with CMake
   # Replace $HOME/kvasir_deps with your actual kvasir_deps location (not ~: the shell leaves it as it is here)
   env CC=clang CXX=clang++ cmake .. \
     -DKVASIR_ROOT=$HOME/kvasir_deps/Kvasir_SDK \
     -DCHIP_ROOT=$HOME/kvasir_deps/chip_rp2350 \
     -DUSE_FORCE_FETCH=ON
   ```

3. **Build the project:**

   ```bash
   cmake --build . --parallel $(nproc)
   ```

4. **Flash the firmware:**

   ```bash
   make flash_debug
   ```

5. **View the log (optional):**

   ```bash
   make log_debug
   ```

**The short way, with [just](https://github.com/casey/just) and [Ninja](https://ninja-build.org):** instead of the steps
above, clone `Kvasir_SDK`, `chip_rp2350` and `kvasir_devices` next to this project and run in the project

```bash
just flash debug   # configures build/, builds, flashes
just log debug
```

`just` alone lists the other commands. Without the three repositories next to the project, the first configure fetches
them. Do not mix the two ways: `just` works with Ninja only and deletes a `build/` that the steps above have made.

See the [Make Targets Reference](#make-targets-reference) section for all available build configurations and commands.

### Without SEGGER's Software

The project configures and builds without it; the first configure says "JLinkExe not found". Three ways to the board
then:

- **A Kvasir debug probe** on USB: configure with `-DKVASIR_DEBUG_PROBE=usb` (or later: `cmake
  -DKVASIR_DEBUG_PROBE=usb build`). `flash_<config>`, `log_<config>`, `reset` and `connect` go through it. USB needs
  `libusb` and `pkgconf` on the PC when the printer is built. A probe on the network: `net`, or `host:<address>`.
- **No probe**: copy `<config>_flash.uf2` onto the board
  ([Picotool & UF2](#alternative-flashing-method-picotool--uf2)). There is no log then.
- **A J-Link after all**: install the [J-Link Software](https://www.segger.com/downloads/jlink/) and configure again
  (`cmake build`). The next build of `log_<config>` makes the printer with it.

---

## Build Output

After building, you'll find the firmware files in the build directory:
- `*.uf2` - Drag-and-drop firmware for RP2350
- `*.elf` - ELF executable with debugging symbols for GDB/debugger
- `*.bin` - Raw binary firmware
- `*.hex` - Intel HEX format firmware
- `*.map` - Memory map showing symbol addresses and section layout
- `*.lst` - Assembly listing with source code
- `*_string_constants.json` - Contains all UC_LOG strings

---

## Flashing/Debugging with Docker

When using Docker (Options 1 or 2), the recommended approach is to use **JLinkRemoteServer**. This is required on Windows because Docker Desktop doesn't expose USB devices to containers.

### Prerequisites

- [SEGGER J-Link Software](https://www.segger.com/downloads/jlink/) installed
- JLinkRemoteServer (included with J-Link Software)
- J-Link probe connected to your RP2350 board

### Quick Setup

**For VSCode Dev Container users (Option 1):**

JLinkRemoteServer is automatically started when you open the dev container. No manual setup required!

**For Docker manual setup users (Option 2):**

1. **Start JLinkRemoteServer on your host machine:**

   **Windows:**
   ```powershell
   JLinkRemoteServer.exe
   ```

   **Linux/Mac:**
   ```bash
   JLinkRemoteServer
   ```

   Leave it running in the background (listens on port 19020 by default).

2. **That's it!** The project is pre-configured to connect to your host machine.

### Custom Network Setup

If you need to use a different IP address (e.g., JLinkRemoteServer on another machine):

**For VSCode users:**

By default, JLink IP is automatically detected:
- On **Linux**: Uses `127.0.0.1` (localhost)
- On **Windows**: Auto-detects the Windows host IP

To override with a custom IP address, create `.devcontainer/jlink.conf` with:
```
JLINK_IP=192.168.1.100
```

**Note:** After creating or modifying `jlink.conf`, you need to rebuild the container:
- Press `F1` → `Dev Containers: Rebuild Container Without Cache`

**For command-line builds:**
```bash
cmake .. -DJLINK_IP=192.168.1.100
```

Replace `192.168.1.100` with your JLinkRemoteServer's IP address.

### Notes

- **VSCode Dev Container users:** JLinkRemoteServer starts automatically
- **Docker manual setup users:** You must start JLinkRemoteServer manually whenever you want to flash or debug

---

## Alternative Flashing Method: Picotool & UF2

If you don't have a J-Link probe, you can flash the firmware using the UF2 files generated during the build process. This method works with all setup options (Dev Container, Docker, or Native).

### Using BOOTSEL Mode (No Debug Probe Required)

1. **Enter BOOTSEL mode:**
   - Disconnect the RP2350 from USB
   - Hold down the BOOTSEL button
   - Connect USB while holding the button
   - Release the button
   - The device appears as a USB mass storage device

2. **Flash using UF2 file:**
   ```bash
   # Simple drag-and-drop method (adjust path to your build directory)
   cp docker_build/debug_flash.uf2 /media/RPI-RP2/

   # Or use picotool
   picotool load docker_build/debug_flash.uf2
   ```

### Using Picotool (Direct Upload)

This template has no USB in its Startup list, so the board has to be in BOOTSEL mode (above) for every load:

```bash
# Flash debug firmware and start it (adjust path to your build directory)
picotool load -x docker_build/debug_flash.uf2

# Flash release firmware
picotool load -x docker_build/release_flash.uf2

# Flash sanitize firmware
picotool load -x docker_build/sanitize_flash.uf2
```

Picotool can also reboot a running board into BOOTSEL mode by itself (`picotool load -x -f`, no button), but only if
the firmware on it carries picotool's USB reset interface. The example `238_usb_dev_loop` in the repository
`test_examples` has the few lines that add it, next to a USB serial port for text.

See the [Make Targets Reference](#make-targets-reference) section for details on available build configurations.

---

## Your Next Steps

1. **Your pins**: add them to `HW::Pin` in `src/HWConfig.hpp`, and the ones the program drives itself to `PinConfig`.
2. **A driver**: include it (`<chip/rp_common/UART.hpp>`, `I2CQueued.hpp`, `ADC.hpp`, `pwm.hpp` ...), give it a config
   struct and put it into the Startup list. Its `isrPriority` is 0, the level of SysTick: the log of this template takes
   lines from interrupts of one level. For several levels give the log in `src/kvasir_config.hpp` an ISR policy
   ([uc_log](https://github.com/dominicpoeschko/uc_log), "ISR log rings"); a level that does not fit stops the build.
3. **A part on the bus**: add `kvasir::devices` under `LIBRARIES` in `CMakeLists.txt`.
   [kvasir_devices](https://github.com/kvasir-io/kvasir_devices) has drivers for sensors, displays and memories, and the
   network stack.
4. **A watchdog**: `Kvasir::Health` feeds it only while the program is healthy.

The repository `test_examples` has a small program for each of these. Its README starts with a path of eight: `01_blink`,
`02_hello_log`, `04_gpio_irq` (an interrupt), `05_pwm_fade` (a driver and its config), `82_main_loop_hooks` (`turn()`),
`19_i2c_bh1750` (a sensor), `164_runtime_standard` (the crash report) and `98_health_watchdog`.

---

## CI/CD

The project includes a GitHub Actions workflow that automatically builds firmware on every push to `master`.

Artifacts are available in the Actions tab after each build.

---

## Make Targets Reference

### Build Targets
| Command | Description |
|---------|-------------|
| `make debug` | Debug build with symbols and logging |
| `make release_log` | Optimized build with logging enabled |
| `make release` | Fully optimized build without logging |
| `make sanitize` | Optimized build with logging and the undefined behavior (UB) sanitizer |

### Flash Targets
| Command | Description |
|---------|-------------|
| `make flash_debug` | Flash the debug build to device |
| `make flash_release_log` | Flash the release build (with logging) |
| `make flash_release` | Flash the release build (no logging) |
| `make flash_sanitize` | Flash the sanitizer build |

### Log Targets
| Command | Description |
|---------|-------------|
| `make log_debug` | View the log of the debug build |
| `make log_release_log` | View the log of the release build |
| `make log_sanitize` | View the log of the sanitizer build |

---

## License

See [LICENSE](LICENSE) file for details.
