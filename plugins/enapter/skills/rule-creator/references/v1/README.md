# Rule Engine v1 Skill Reference

Use this skill when writing/rewriting a rule for **Enapter Gateway 2.x.x** OR **Enapter Gateway 3.x.x**.

## Overview

Rule Engine v1 rules are Lua 5.3 scripts. A rule reads device telemetry, evaluates logic, and executes device commands or persists state.

## Core Concepts

- Rule code is plain top-level Lua — there's no `enapter.main()` entrypoint or scheduler-driven lifecycle like blueprint Lua scripts have; the whole script body runs each rule evaluation cycle (rely on `time`/`storage` for state across runs, not module-level "setup once" code).
- `enapter.device(id)` / `enapter.devices()` are the entrypoints for all device interaction.
- `RULE_ID` and `TIMEZONE` are always-available constants — use `TIMEZONE` for all time-window checks.
- Some higher-level automation helpers (e.g. `electrolysers.control_dryer`, `electrolysers.pid_output_pressure_manager`, `electrolysers.power_manager`, and a `controller()` state-machine helper) are used in official Enapter use-case guides but are not part of the core documented API pages — treat them as example/extension-library functions and follow the exact call shape shown in [patterns.md](./patterns.md) and the linked use-case guides rather than inventing new arguments for them.

## Reading Order

1. Check [api.md](./api.md) for the Lua API reference (enapter, devices, extensions, constants, json, storage, time).
2. See [patterns.md](./patterns.md) for preferred coding patterns and the official use-case examples.
3. Read [gotchas.md](./gotchas.md) for troubleshooting and pitfalls.
