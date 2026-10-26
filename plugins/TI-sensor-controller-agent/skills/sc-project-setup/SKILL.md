---
name: sc-project-setup
description: Agent-executed workflow to take a Sensor Controller project from idea to running on a LaunchPad. The agent checks the environment, finds the installed SimpleLink SDK through the CCStudio MCP servers, creates the .scp project, generates scif.c/scif.h with the Sensor Controller Studio CLI, sets up and builds the CCS project, and flashes the device. Use for requests to create, set up, build, flash, or regenerate a Sensor Controller project, and for build-error and power-optimization troubleshooting.
---

# Sensor Controller Project Setup

The agent performs every step below itself. Do not hand the user a list of GUI clicks. Ask the user only for inputs that cannot be discovered (target device, pins, sampling behavior) and for approval before flashing.

Tool names for the CCStudio MCP servers are not fixed across releases. List the available `ccs`/CCStudio MCP tools at the start of the session and map each action below to the matching tool. If a needed capability has no MCP tool, use the CCStudio command-line project tools (see Troubleshooting) and tell the user which fallback you used.

---

## Step 1: Check the environment

1. **CCStudio version.** Confirm the CCStudio MCP servers are reachable. They exist only in CCStudio IDE **v20.5 or later** with "Enable CCStudio ecosystem MCP servers" turned on (Help > Get Started with AI). If they are not reachable, stop and tell the user to upgrade or enable them. Do not fall back to manual instructions.
2. **Sensor Controller Studio CLI.** Locate `sensor_controller_studio_cli` (`.exe` on Windows):
   - On `PATH`, then a search of the usual install locations for the current OS (for example the Program Files folders on Windows, `/opt`, `~`, and the home directory on Linux). If still not found, ask the user for the install directory. Do not assume a default path.
   - The SCS docs list the CLI for Windows and 64-bit Linux only. On macOS, tell the user the CLI may be unavailable and ask them to confirm before continuing.
   - Run it with `-v` and record the version. Exit code 0 means it works.
   - If it is missing, stop and tell the user to install Sensor Controller Studio from [ti.com/tool/SENSOR-CONTROLLER-STUDIO](https://www.ti.com/tool/SENSOR-CONTROLLER-STUDIO). Do not continue without it, because `scif.c` cannot be produced any other way.
3. **Record the SCS install directory** as `<SCS_INSTALL_DIR>`, the parent of the CLI's `bin/` directory. The framework templates (`resources/fw_templates`, `resources/osal_defs`) and `examples/` live under it.

## Step 2: Find the SimpleLink SDK

Query the CCStudio MCP servers for the SDK products CCStudio has discovered. Do not ask the user for a path and do not tell them to set CCS variables.

1. Pick the SDK that matches the target device:

   | SDK | Use for |
   |---|---|
   | SimpleLink CC2640R2 SDK | CC2640, CC2650, CC2640R2 |
   | SimpleLink CC26x2 SDK | CC2642R, CC2652R |
   | SimpleLink CC13x0 SDK | CC1310, CC1350 |
   | SimpleLink CC13x2 SDK | CC1312R, CC1352R |

2. If a matching SDK is found, record its install directory and version, and continue.
3. If none is found, tell the user which SDK is needed and where to get it ([ti.com/wireless-connectivity](https://www.ti.com/wireless-connectivity)), then stop until it is installed and CCStudio has rescanned.

## Step 3: Gather project inputs

Ask once, in a single question, for anything not already stated:

- Target device and package (for example CC2650F128, QFN48 7x7) and LaunchPad
- What the task does: resource (ADC, I2C, SPI, GPIO, comparator), pins, sampling rate, alert condition
- Project name and output directory

Use `sc-examples-catalog` to propose the closest starter example. Use `sc-resource-api` and `sccode-language` for the task content.

## Step 4: Create the SCP project

Create the `.scp` file yourself. Do not ask the user to open Sensor Controller Studio.

1. Copy the closest example `.scp` from `<SCS_INSTALL_DIR>/examples/` to `<project>/<name>.scp`. Starting from an example avoids hand-writing the XML structure from scratch.
2. Edit the XML to set the device and package, operating system (OSAL None for bare-metal), task name, the Initialize/Execute/Terminate/EventHandler code, selected resources, cfg/input/output/state fields, and the I/O mapping (symbolic names such as `AUXIO_A_SENSOR_INPUT` to DIO numbers).
3. Validate by running the code generator in Step 5. Exit code 3 means the project failed to load, which usually means malformed XML. Read the message, fix, and retry.

## Step 5: Generate the SCIF driver

Run the CLI from the project directory:

```
sensor_controller_studio_cli -g <name>.scp -o source -s -q
```

- `-o source` writes `scif.c`, `scif.h` and the other outputs into `source/`. A relative path is relative to the `.scp` file.
- `-s` skips writing when nothing relevant changed, which avoids needless rebuilds.
- Exit codes: 0 success, 2 invalid parameter, 3 project load failed, 4 code generation failed, 5 patch integrity failed, 6 other. Report the CLI message for any non-zero code and fix the SCCode or project before continuing.

To check whether committed output is stale without overwriting it, add `-c` and drop `-s`. A non-zero exit means `scif.c`/`scif.h` no longer match the `.scp`.

> **Never hand-edit `scif.c` or `pAuxRamImage[]`.** It is generated bytecode. Change the SCCode in the `.scp` and regenerate.

### What changes between generations

| Item | Location | Notes |
|---|---|---|
| `pAuxRamImage[]` | `scif.c` | Changes every time SCCode changes |
| `SCIF_TASK_DATA_ADDR` | `scif.h` | Changes when task struct layout changes |
| `pScifTaskDataStructInfoLut` | `scif.c` | Changes when struct sizes change |
| AUX RAM addresses in `scifDriverSetup` | `scif.c` | Changes when image layout changes |
| Task data struct typedef | `scif.h` | Changes when output/input/cfg/state fields change |

## Step 6: Copy the framework files

Copy these from `<SCS_INSTALL_DIR>/resources/` into `source/`:

| From | To |
|---|---|
| `fw_templates/scif_framework__0.c` | `source/scif_framework.c` |
| `fw_templates/scif_framework__0.h` | `source/scif_framework.h` |
| `osal_defs/scif_osal_none__0.c` | `source/scif_osal_none.c` |
| `osal_defs/scif_osal_none__0.h` | `source/scif_osal_none.h` |

In `scif_framework.c`, replace the single line `#include "<<<osal_c_file>>>"` with `#include "scif_osal_none.c"`. Make no other edit. The framework files never change after this, so skip this step on regeneration.

Then write `source/main.c` using `scif-driver-api` (init, start tasks, alert callback, acknowledge).

Project layout:

```
my_project/
├── my_project.scp
├── source/
│   ├── main.c
│   ├── scif.c / scif.h              <- generated (Step 5)
│   ├── scif_framework.c / .h        <- copied (Step 6)
│   └── scif_osal_none.c / .h        <- copied (Step 6)
└── ccs/
    └── my_project.projectspec
```

## Step 7: Create and configure the CCS project

Use the CCStudio MCP servers. Do not ask the user to use File > Import or New Project.

1. Write `ccs/<name>.projectspec` for the target device, using the SDK directory found in Step 2 and the settings below. For other device families, take the settings from the matching SDK example's `.projectspec`.
2. Import the project through the MCP project tools and confirm it appears with the right device and toolchain.
3. Make sure `scif_osal_none.c` is **excluded from the build**. It is compiled through `#include` inside `scif_framework.c`; building it twice causes duplicate-symbol errors.

Settings for CC2650F128 with the CC2640R2 SDK (adapt per device):

```
Compiler:
  --silicon_version=7M3 --little_endian --code_state=16 --abi=eabi -me
  --gcc --c99 --gen_func_subsections=on
  -DDeviceFamily_CC26X0
  -I${PROJECT_ROOT}
  -I${SDK}/source
  -I${SDK}/source/ti/devices/cc26x0
Linker:
  ${SDK}/source/ti/devices/cc26x0/driverlib/bin/ccs/driverlib.lib
Linked SDK files:
  ${SDK}/source/ti/devices/cc26x0/linker_files/cc26x0f128.cmd
  ${SDK}/source/ti/devices/cc26x0/startup_files/ccfg.c
  ${SDK}/source/ti/devices/cc26x0/startup_files/startup_ccs.c
```

Where the SDK path is passed as a project variable, define it in the projectspec or workspace through the MCP tools rather than asking the user to edit preferences.

## Step 8: Build

Build the project through the CCStudio MCP build tool and read the diagnostics it returns.

- On errors, use the table below, fix the cause, and rebuild. Repeat until the build is clean.
- If the error is in SCCode behavior or the generated image, go back to Step 4/5, change the `.scp`, regenerate, and rebuild.
- Do not report the build as done until it succeeds with zero errors.

| Error | Cause | Fix |
|---|---|---|
| `undefined reference to pAuxRamImage` | `scif.c` not in project | Add `scif.c` to project sources |
| `undefined symbol scifOsalRegisterCtrlReadyCallback` | Framework not in project | Add `scif_framework.c` |
| `duplicate symbol scifOsalEnterCriticalSection` | `scif_osal_none.c` compiled twice | Exclude `scif_osal_none.c` from the build |
| `cannot open source file "ti/devices/cc26x0/..."` | SDK include path wrong | Re-check the SDK directory from Step 2 in the include paths |
| `undefined reference to scifStartRtcTicksNow` | Wrong framework file | Use the project-specific `scif.c` from Step 5 |

## Step 9: Flash and verify

Flashing changes hardware state, so confirm with the user once ("Build is clean. Flash to the connected <LaunchPad> now?") unless they already asked you to flash.

1. Through the CCStudio debug MCP server, detect the connected debug probe and target. If none is found, say so and stop.
2. Load the built image, run to `main()`, resume.
3. Verify behavior. Read the debugger console or the serial-port MCP server output, and read variables/AUX RAM output fields where useful. Compare against what the task should do (for example ADC values changing, alert firing).
4. If the behavior is wrong, return to Step 4. Use the core-reset tool between runs when the device is stuck.

## Updating after SCCode changes

1. Edit the SCCode in the `.scp`.
2. Run the Step 5 CLI command.
3. Rebuild (Step 8) and reflash (Step 9).

Framework files do not change.

---

## Debugging without hardware

Sensor Controller Studio has a built-in simulator and task-testing panel, but they are GUI-only. When the user wants to step through SCCode, say so and let them open the `.scp` in SCS. For automated checks, rely on the build, flash, and run-time logging (`fwRtlLogU16`) flow above.

## Troubleshooting

- CCStudio command-line project tools (create, build, import) are documented in the CCStudio User's Guide, section "Creating and Building Projects from Command Line". Use them only when an MCP tool is missing.
- If `sensor_controller_studio_cli` exits 5, the SCS patch set is incomplete. Ask the user to reinstall or re-run the SCS update service.

## Power optimization tips

- Use `scifOsalDisableAuxDomainAccess()` between AUX RAM accesses to allow AUX to power down.
- Use `PRCMSleep()` in the System CPU main loop instead of a busy-wait spin.
- Reduce `ADC_SAMPLE_HZ` to lower duty cycle. At 1 Hz, the SC runs for ~50 µs every second.
- Use event-driven execution (EventHandler) instead of RTC scheduling when possible. The SC then runs only on actual events.
- Use `ADC_SAMPLE_TIME_2P7_US` (shortest) unless your sensor needs settling time.
- If you only need threshold detection (not the raw value), use the ADC Window Monitor resource. It generates zero alerts for in-range values.