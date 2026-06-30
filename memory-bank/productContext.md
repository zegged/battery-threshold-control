# Product Context

## Why This Exists

Some Linux laptops expose battery charge threshold controls through kernel sysfs, but users often need larger power-management tools to configure them conveniently. This project exists to provide a focused alternative that manages only charge thresholds.

## Problems It Solves

- Lets users inspect current battery threshold state from a simple tool.
- Lets users set common threshold profiles without installing TLP.
- Avoids running a broad power-management daemon for a narrow battery-threshold task.
- Gives clear unsupported-hardware feedback when the kernel does not expose the required sysfs files.

## Intended User Experience

The CLI should be straightforward:

- Show detected batteries and current threshold values.
- Apply safe, validated threshold changes.
- Offer simple presets for common charging strategies.
- Explain permission or kernel errors clearly.

The later GUI should be simple and desktop-friendly:

- Show current battery state and thresholds.
- Provide buttons for presets.
- Optionally allow manual start/end input.
- Ask for elevated privileges only when applying writes.

## Product Boundaries

This project should not become a general power-management app. It should avoid CPU, display, sleep, thermal, fan, or profile management features unless the project scope is explicitly changed.
