# Active Context

## Current Focus

The memory bank has been initialized from `memory-bank/Brief.txt`.

The next implementation task, when explicitly requested, is the CLI MVP.

## Current Decisions

- Build the project in Python.
- Keep threshold logic in a GUI-independent core module.
- Use sysfs feature detection instead of vendor/model detection.
- Prefer `pkexec` or a narrow privileged helper for write operations.
- Defer persistence until reboot behavior is verified and persistence is explicitly requested.

## Immediate Next Steps

When implementation begins:

1. Create the Python package structure.
2. Add core battery discovery and status reading against injectable sysfs roots for testability.
3. Add threshold validation, presets, and write-order logic.
4. Add CLI argument parsing for status and set/preset operations.
5. Add focused unit tests using fake sysfs directories.

## Open Questions

- Which CLI interface shape should be used for the MVP commands.
- Which GUI toolkit should be used later.
- Whether threshold values persist naturally across reboot on the target machine.
