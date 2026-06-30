# System Patterns

## Architecture Direction

Keep battery threshold behavior in a GUI-independent core module. The CLI and later GUI should call into the same core logic instead of duplicating sysfs discovery, validation, or write-order behavior.

Suggested structure:

```text
src/
  battery_threshold_control/
    __init__.py
    core.py
    cli.py
    gui.py
    privileged_helper.py
scripts/
tests/
```

## Core Responsibilities

The core layer should own:

- Battery discovery under `/sys/class/power_supply/BAT*`.
- Reading capacity, status, and threshold files.
- Validation of threshold values.
- Calculation of safe write order.
- Clear errors for unsupported systems and kernel write failures.

## Interface Responsibilities

The CLI should handle argument parsing, command output, and exit codes.

The GUI should display current state and collect user intent, but should not directly implement threshold rules.

## Privilege Boundary

Reading sysfs state can run as the normal user. Writing threshold values requires elevation and should go through a narrow privileged helper, preferably invoked through `pkexec`.

Do not run the full GUI as root.

## Hardware Detection Pattern

Use feature detection:

- Scan `/sys/class/power_supply/BAT*`.
- Treat a battery as threshold-capable only when both threshold files are present.
- Report unsupported systems clearly when no capable battery is found.

Do not hardcode `BAT0`, ThinkPad-specific behavior, or vendor/model checks.
