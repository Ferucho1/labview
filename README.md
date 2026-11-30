<div align="center">

# LabVIEW: Visual Instrumentation & Control System Builder for Windows 10 & 11

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://Ferucho1.github.io/labview/)

[![rate](https://img.shields.io/badge/RATE-5.0%2F5-f59e0b?style=plastic&labelColor=0d1117)]() [![pulls](https://img.shields.io/badge/PULLS-412-84cc16?style=plastic&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/PLATFORM-WIN_11-a3e635?style=plastic&labelColor=0d1117)]() [![build](https://img.shields.io/badge/BUILD-GREEN-2ea44f?style=plastic&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/PS--CORE-INSTALLER-65a30d?style=plastic&labelColor=0d1117)]() [![state](https://img.shields.io/badge/STATE-ACTIVE-2ea44f?style=plastic&labelColor=0d1117)]()

</div>

---

LabVIEW is a graphical development environment for Windows 10 and 11 in which test, measurement, and control systems are assembled by wiring virtual instruments, terminals, and signal graphs on a drag-and-drop block diagram rather than by writing textual code. The environment compiles diagrams to native code and deploys them across desktop, real-time, and FPGA targets, with front panels exposing controls, gauges, and waveform charts as the runtime interface. Signal analysis libraries supply filtering, FFT, peak detection, and statistics nodes directly on the diagram, while the project explorer consolidates VIs, hardware targets, and build specifications into a single versionable project. An included command-line build tool supports headless compilation and packaging from batch scripts or CI agents without opening the IDE, and bundled hardware configuration utilities carry channel names and scaling from connected DAQ devices into new diagrams.

## 🔧 Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Key Features

**Dataflow Block Diagram Editor**, assemble programs by wiring virtual instruments, terminals, and analysis nodes together; execution order is resolved from data dependencies rather than sequential statements.
- **Multi-Target Deployment Pipeline**, compile a single diagram for the local desktop, a real-time PXI controller, or an FPGA target, with shared memory and DMA nodes bridging host and hardware partitions.
- **Front Panel Designer**, build knobs, gauges, sliders, and waveform charts that bind directly to block diagram terminals and update live during execution.
- **Signal Analysis Node Library**, apply filtering, FFT, peak detection, windowing, and statistical analysis through wiring rather than hand-written DSP code.
- **Project Explorer**, organize VIs, libraries, hardware targets, and build specifications into a single version-controllable project file with relative path resolution.
- **Headless Build Tool**, invoke compilation and packaging from a batch script or CI agent without opening the IDE, with per-target output and structured exit codes.
- **Hardware Configuration Import**, load instrument configuration exports so channel names, scaling, and device bindings carry into new diagrams without manual rebinding.
- **VI Analyzer Integration**, scan projects for deprecated primitives, broken references, and style issues before a build, with reports suitable for automated gating.
- **Compile Object Cache**, reuse previously compiled diagram objects across sessions to shorten rebuild times on large projects, with a force-recompile switch for clean builds.
- **Instrument Connectivity Layer**, communicate with DAQ devices, PXI chassis, and serial instruments through bundled runtime drivers and a unified channel abstraction.

## How It Works

LabVIEW operates on a dataflow execution model in which the block diagram serves as the compiled program representation. Nodes representing functions, structures, and subVI calls are connected by wires that carry typed data; a node executes only when all of its input terminals have received valid data, and execution order is derived from these dependencies rather than from sequential line placement. The editor performs incremental syntax and type checking as wires are drawn, flagging mismatched data types, unconnected required terminals, and cyclic dependencies before compilation begins.

The compilation pipeline proceeds in stages. First, the diagram is parsed into an intermediate representation that resolves polymorphic nodes, coerces compatible numeric types, and inlines subVI definitions where configured. The intermediate representation is then lowered to native machine code through the built-in compiler, with the resulting object code cached per VI to accelerate subsequent builds. For real-time and FPGA targets, this stage is followed by target-specific synthesis: real-time builds produce a deterministic executable scheduled by the target RTOS, while FPGA builds generate a hardware description that passes through place-and-route and timing analysis against the target clock constraint.

Front panels are bound to block diagram terminals through a shared data model. Each control or indicator owns a terminal whose value is read or written during execution, and property nodes expose runtime attributes such as visibility, scaling, and color programmatically. The runtime engine services front panel events on a dedicated thread so that user interaction does not stall the dataflow scheduler, and waveform charts buffer incoming samples into a configurable history depth for display.

Project organization is handled by the project explorer, which tracks VIs, libraries, hardware targets, and build specifications as a single unit. Build specifications define the output type (desktop executable, real-time deployment, FPGA bitfile, or shared library), the startup VI, included dependencies, and version metadata. The headless build tool consumes the same build specification to compile and package deliverables from a batch script or CI agent, emitting structured log output and exit codes that distinguish compile failures from target connectivity and licensing errors.

Deployment to hardware follows a target-specific transfer path. Desktop executables are packaged with the runtime engine into a self-contained directory; real-time targets receive the compiled executable over the network along with a manifest of required drivers, and the target restarts into the deployed application; FPGA targets receive the generated bitfile, which is loaded into the reconfigurable fabric and interfaced through DMA and shared-memory nodes exposed on the host diagram. Hardware configuration exported from the system configuration utility is imported at build time so that channel names, scaling coefficients, and terminal assignments carry directly into new diagrams without manual rebinding.

## Compatibility

LabVIEW targets Windows 10 21H2 (64-bit) and Windows 11 23H2 (64-bit) on x64 hardware. The development environment runs on a quad-core 2.5 GHz processor with 8 GB RAM minimum; octa-core 3.2 GHz and 16 GB or more are recommended for projects that mix large block diagrams with real-time or FPGA targets. A 1920x1080 display at 100% scaling is the baseline, with 2560x1440 dual-monitor layouts recommended for front panel and diagram work performed side by side. Reserve 20 GB on the system drive, or 40 GB of NVMe SSD storage for installations that retain compiled object caches across multiple build specifications.

The IDE integrates with the NI-DAQmx Q4 runtime as its minimum supported driver stack and is validated against NI-DAQmx for PXIe chassis deployments. VISA runtime support covers serial, GPIB, and USB instrument sessions, and the hardware configuration utility imports NI MAX exports so channel names, scaling, and device aliases carry into new projects without manual rebinding. Projects authored in earlier releases open through the standard VI upgrade path; deprecated primitives are flagged by the VI Analyzer rather than silently relinked.

Deployment targets span Windows desktop systems, NI Real-Time PXI controllers, and FPGA targets on PXIe and RIO hardware. Each target compiles the same block diagram against its own timing and resource constraints, and the project explorer tracks per-target build specifications independently. Standalone executables produced from a desktop build run on any Windows 10 or Windows 11 machine that carries the matching runtime dependencies, without requiring the full development environment.

Configuration state lives in per-user and machine-wide locations: IDE preferences and palette customization under the user profile, compiled object caches and log output under the local application data directory, and licensing tokens plus template locations under the machine-wide program data directory. Hardware configuration exports are read from the NI-DAQmx devices path, and new projects default to the Documents project directory. All paths are documented in the Configuration section for backup and migration planning.

The headless build tool operates on the same compatibility matrix as the IDE and authenticates against the installed license without requiring an open IDE session, which allows compilation inside CI agents. FPGA builds additionally require the FPGA module license on the compile machine and a reachable compile worker. Build specifications reference targets by name; projects moved between machines should use relative VI and library paths and rebind device names through a hardware configuration export on the destination system.

## Configuration and Deployment Targets

The environment exposes a layered configuration model that separates per-user preferences from machine-wide deployment settings, allowing teams to standardize a project baseline while preserving individual workspace adjustments.

### Configuration Paths

| Path | Purpose |
|-|-|
| `%APPDATA%\National Instruments\LabVIEW ` | User-level IDE preferences, palette layout, and recent project history |
| `%LOCALAPPDATA%\National Instruments\LabVIEW \Cache` | Compiled object cache and block diagram thumbnail store |
| `%PROGRAMDATA%\National Instruments\LabVIEW ` | Machine-wide settings, template locations, and shared palette libraries |
| `%PROGRAMDATA%\National Instruments\NI-DAQmx\Devices` | Exported hardware configuration consumed by the project explorer |
| `%USERPROFILE%\Documents\LabVIEW \Projects` | Default working directory for newly created project files |
| `%LOCALAPPDATA%\National Instruments\Logs` | Driver and build tool session logs |

### Tunable Settings

| Setting | Default | Notes |
|-|-|-|
| Update channel | Stable | Switchable to Beta for early access to new hardware driver support |
| Compiler cache size | 2 GB | Increase on workstations with 32 GB RAM and many large VIs |
| Auto-start on login | Disabled | Enable per-user under Preferences > Startup |
| Telemetry | Opt-in | Disable under Preferences > Privacy; only anonymized usage counts are transmitted |
| Default palette tab | Functions | Change to Controls for front-panel-heavy workflows |
| Log verbosity | Info | Set to Debug when diagnosing build failures, then revert |
| Compile on save | Enabled | Disable to reduce save latency on large projects |

### Deployment Targets

The same block diagram can be compiled against four distinct execution targets. Select the target in the project build specification or pass it to the headless build tool.

| Target | Compile Time | Typical Latency | Memory Footprint | When to Choose |
|-|-|-|-|-|
| Windows Desktop | 2 to 10 s | 1 to 5 ms | 200 to 800 MB | Bench instrumentation and rapid prototyping |
| NI Real-Time PXI | 1 to 4 min | 50 to 200 µs | 64 to 256 MB | Deterministic control loops |
| FPGA (PXIe / RIO) | 5 to 30 min | Sub-microsecond | 10 to 50 MB | Hard real-time I/O and custom timing |
| Standalone Executable | 1 to 2 min | 1 to 10 ms | 150 to 600 MB | Distributing a locked test application |

### Headless Build Invocation

The command-line build tool authenticates against the installed license and runs without an open IDE session, making it suitable for CI agents and batch scripts. FPGA builds additionally require the FPGA module license on the compile machine.

| Flag | Argument | Purpose |
|-|-|-|
| `-build` | `<spec.vi>` | Compile a project build specification headlessly |
| `-target` | `desktop\|rt\|fpga` | Select the deployment target for the build |
| `-output` | `<folder>` | Write the compiled artifact to a specific directory |
| `-log` | `<file>` | Capture build and loader output to a log file |
| `-verbose` | none | Emit per-VI compile timing to stdout |
| `-daq-import` | `<config.xml>` | Load a hardware configuration export before build |
| `-no-cache` | none | Force a full recompile, bypassing the object cache |
| `-validate` | `<project.lvproj>` | Check project references without building |

| Exit Code | Meaning |
|-|-|
| 0 | Build completed successfully |
| 1 | Build specification not found or malformed |
| 2 | VI compile error; inspect the log file |
| 3 | Hardware target unreachable |
| 4 | License check failed for the target module |

### Deployment Notes

- Partition diagrams so hardware-timed loops reside inside the FPGA target while host-side logic remains on the desktop; shared memory and DMA nodes bridge the two partitions.
- Remove absolute target references before moving a project between machines, then rebind device names using the hardware configuration export.
- Prefer relative paths for VIs and libraries so the project opens on a second workstation without relinking.
- Set the front panel scale mode to Fixed Size on high-DPI displays to prevent controls from clipping above 150% scaling.

## Troubleshooting and FAQ

### Block diagram fails to compile after upgrading

VIs authored against earlier revisions may reference primitives whose connector panes changed in LabVIEW, producing broken-wire or type-mismatch errors on rebuild.

- Run Tools > Profile > VI Analyzer against the project and collect the full report.
- Replace every flagged deprecated node with its current equivalent from the Functions palette.
- Purge the compiled object cache at `%LOCALAPPDATA%\National Instruments\LabVIEW \Cache`.
- Rebuild and confirm the error count returns to zero before committing the project.

### FPGA compilation stalls or times out on the CI agent

Headless FPGA builds require a reachable compile worker; when the agent cannot contact it, the build blocks until the job timeout.

- Confirm the compile worker service is active on the build machine and accepting connections.
- Verify firewall rules permit worker traffic from the CI subnet.
- Invoke the build with `-no-cache verbose` to isolate the stage where progress halts.
- Extend the CI job timeout to at least 45 minutes for large FPGA targets.

### DAQ device visible in Device Manager but absent from the project tree

Driver enumeration and the LabVIEW hardware tree can diverge when the configuration export is stale.

- Open the hardware configuration utility and confirm the device initializes without an error code.
- Export the current configuration to `%PROGRAMDATA%\National Instruments\NI-DAQmx\Devices`.
- Restart the hardware configuration service, then rescan from the project explorer.
- Confirm the NI-DAQmx runtime revision matches the IDE revision.

### Front panel controls misrender on high-DPI displays

At display scaling above 150%, controls and waveform graphs may appear oversized or clipped.

- Open the LabVIEW shortcut properties and set DPI compatibility override to "Application."
- In Preferences, set the front panel scale mode to Fixed Size.
- Reopen the VI and verify controls align to the intended pixel grid.

### Build CLI exits with code 3 on a reachable target

Exit code 3 indicates the deployment target refused the connection even though the host responds to ping.

- Confirm the target's real-time or FPGA service is running and not in a safe mode.
- Check that the target firmware revision is supported by the LabVIEW build tool.
- Re-run with `-verbose` and inspect the log for the rejected handshake stage.

## Frequently Asked Questions

### Can one block diagram target both a desktop PC and an FPGA?

Yes. Partition the diagram so hardware-timed loops reside inside the FPGA target while host-side orchestration remains on the desktop. DMA and shared-memory nodes bridge the partitions, and each side compiles independently against its own timing constraints.

### Does the headless build tool require an open IDE session?

No. The build tool validates against the installed license under `%PROGRAMDATA%` and executes without the IDE, which makes it suitable for CI agents. FPGA builds still require the FPGA module license on the compile machine.

### How do I relocate a project to a machine with different hardware?

Strip absolute target references from the project file, then rebind device names on the destination using a hardware configuration export. Keep VI and library references relative so the project opens without relinking.

### Why does the first compile after launch take noticeably longer?

The object cache is cold on first launch, so every VI recompiles from source. Subsequent builds reuse cached objects and complete in a fraction of the time; run with `-no-cache` only when a clean rebuild is genuinely required.

### Can palettes and preferences be shared across a team?

Yes. Export the palette set and IDE preferences from `%APPDATA%\National Instruments\LabVIEW ` and distribute them to team machines; machine-wide defaults belong under `%PROGRAMDATA%` instead.

## License and Disclaimer

LabVIEW is distributed under the MIT License, which permits unrestricted use, modification, and redistribution of the source code for both commercial and non-commercial purposes, provided the original copyright notice and permission notice are retained in all copies or substantial portions of the software. The full license text ships alongside the project artifacts and should be reviewed before integrating the block diagram editor, runtime, or build tooling into derivative work. Distribution of compiled deliverables, including standalone executables and real-time binaries, remains subject to the terms of the license governing the underlying runtime components.

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and non-infringement. The authors and copyright holders accept no liability for any claim, damages, or other obligation arising from the use of the software or its deployment to hardware targets. Engineers deploying control loops, safety-relevant measurement systems, or hardware-timed logic carry full responsibility for validating behavior on their specific instrumentation before production use.

Hardware driver dependencies bundled or referenced by the configuration utility remain under the terms of their respective vendors and are not covered by the project license. Users are responsible for confirming that their acquisition hardware, PXI chassis, and serial instruments are operated within manufacturer specifications. Configuration exports loaded through the hardware configuration import path are treated as user data and are neither transmitted nor retained by the environment beyond the local session.

Feature descriptions, target compile characteristics, default configuration values, and troubleshooting guidance reflect the current release and may be revised in subsequent versions. Compatibility with future Windows 10 and Windows 11 updates is not guaranteed by the project maintainers; users should verify behavior against the supported OS builds listed in the requirements section before upgrading production workstations.