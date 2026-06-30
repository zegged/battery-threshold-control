# Project Brief

`battery-threshold-control` is a lightweight open-source Linux utility for reading and setting laptop battery charge thresholds through the kernel sysfs power-supply interface.

## Core Goal

Provide a small tool that manages only battery charge thresholds, without depending on TLP or running a broad power-management daemon.

## Supported Interface

The project targets systems that expose threshold files under battery devices in `/sys/class/power_supply/BAT*`:

- `charge_control_start_threshold`
- `charge_control_end_threshold`

The tool must scan available `BAT*` devices and use feature detection. It must not hardcode a specific vendor, laptop model, or battery name.

## Initial Target

The initial test machine is a Lenovo ThinkPad P16 Gen 3 running Ubuntu 24.04. Documentation may mention this as a tested platform, but behavior should remain feature-based.

## Product Scope

The first implementation target is a CLI MVP that can:

- Detect available batteries under `/sys/class/power_supply/BAT*`.
- Show battery name/path, capacity, status, start threshold, and end threshold.
- Set thresholds with validation.
- Apply named presets:
  - `conservation`: start `75`, end `80`
  - `balanced`: start `80`, end `90`
  - `full`: start `95`, end `100`
- Report unsupported systems clearly when the sysfs threshold files are missing.

After the CLI works, the project can add a simple Linux desktop GUI that shows battery state, offers preset buttons, optionally allows manual threshold entry, and uses a safe privileged helper for writes.

## Safety Constraints

Writing threshold files requires root permissions. The whole GUI must not run as root. Write operations should use a safe privileged helper approach, preferably `pkexec`.

Threshold values must be validated:

- Values must be integers.
- `0 <= start <= end <= 100`.
- Kernel write rejections must produce clear user-facing errors.

Threshold writes must respect ordering constraints:

- If increasing `start` above the current `end`, set `end` first.
- If decreasing `end` below the current `start`, set `start` first.

## Persistence

Do not add persistence automatically in the first version. First verify whether thresholds persist naturally across reboot. If needed later, add an optional systemd service only when explicitly requested.

## Packaging

Packaging is deferred. Later work may add a `.desktop` file and consider Debian package or AppImage support.
