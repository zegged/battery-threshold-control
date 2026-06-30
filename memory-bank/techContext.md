# Technical Context

## Language

Use Python for the initial implementation.

## Target Platform

Linux systems with battery charge threshold support exposed through:

- `/sys/class/power_supply/BAT*/charge_control_start_threshold`
- `/sys/class/power_supply/BAT*/charge_control_end_threshold`

Initial manual testing is expected on Lenovo ThinkPad P16 Gen 3 / Ubuntu 24.04, but implementation must remain feature-based.

## Development Setup

Expected project files:

- `pyproject.toml` for Python project metadata and tooling.
- `src/battery_threshold_control/` for package code.
- `tests/` for unit tests.

The exact dependency set has not been chosen yet.

## Testing Focus

Add unit tests for:

- Battery discovery.
- Threshold parsing and validation.
- Preset resolution.
- Write-order logic.
- Clear handling of missing sysfs threshold files.

Tests should avoid requiring real battery hardware by using temporary fake sysfs directories.

## Privileged Writes

Writing threshold files requires root permissions. The preferred direction is a narrow helper invoked with `pkexec`, especially for GUI use.

## Technical Constraints

- Do not depend on TLP.
- Do not require a broad power-management daemon.
- Do not hardcode `BAT0`.
- Do not hardcode ThinkPad behavior.
- Do not add automatic persistence in the first version.
