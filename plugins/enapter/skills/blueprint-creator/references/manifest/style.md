# Manifest Style Guide

## Naming Conventions

- Use `snake_case` for all field names (telemetry keys, property keys, alert names, command names, argument names, configuration group/parameter names).
- Use `display_name` values in **Title Case** (e.g. `Battery Voltage`, not `battery voltage`).
- Alert names should be lowercase snake_case matching their meaning (e.g. `communication_failed`, `overtemperature`).
- Numeric counts in names must be separated by underscore (e.g. `source_1_closed`, `phase_2_voltage`, not `source1_closed`, `phase2_voltage`).

## Ordering Convention

Recommended top-level key order in `manifest.yml`:

```yaml
blueprint_spec: device/3.0
display_name: ...
description: ...
icon: ...
category: ...
license: MIT
author: ...
contributors: ...   # optional
support: ...

implements: ...     # optional, profiles

runtime: ...

configuration: ...  # if device needs connection config

properties: ...
telemetry: ...
alerts: ...
commands: ...       # optional
command_groups: ... # if commands are present

.cloud: ...         # optional, UI hints
```

## Telemetry Field Conventions

- Always declare a `status` field with an explicit enum.
- Only declare `conn_alerts` (type `alerts`) when the device has its own operational alerts.
- Use consistent enum keys matching Lua script values exactly.

## Icon Selection

The `icon` field must use either:
- An **Enapter icon** (prefix `enapter-`): preferred when a matching icon exists — see [`icons.md`](icons.md) for the full catalog with preview URLs and a quick-lookup table.
- A **Material Community icon**: https://static.enapter.com/rn/icons/material-community.html (no prefix needed).

**Workflow:**
1. Check the "Quick Lookup by Device Type" table in `icons.md` first.
2. If one clear match → use it.
3. If several plausible options → show them to the user with PNG preview URLs and ask them to pick.
4. If no good match → fall back to `enapter-module-din-1` or `enapter-plc` and note the limitation.

## YAML Conventions

- Use 2-space indentation.
- Prefer block scalars (`|`) for multi-line descriptions.
- Avoid unnecessary quoting — only quote strings containing YAML special characters (`:`, `#`, `{`, etc.).
- Boolean values: use `true`/`false`, not `yes`/`no`.
