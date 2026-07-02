# Rule Engine v3 Skill Reference

Use this skill when writing/rewriting a rule for **Enapter Gateway 3.x.x**.

## Overview

Rule Engine v3 rules are Lua 5.3 scripts. Unlike v1's "whole script re-runs each evaluation" model, v3 rules use an explicit `scheduler` module to register periodic callbacks, similar in spirit to Blueprint v3 Lua scripts.

## Core Concepts

- Use `scheduler.add(period_ms, fn)` to register periodic work; there's no implicit "run every evaluation" loop like v1.
- `enapter.device(id)` / `enapter.devices()` are the entrypoints for device interaction, same idea as v1, but the device object's API differs (methods like `device.online()`, `device.property(name)`, `device.commands.start/response` are new).
- `storage` in v3 has only two scopes — private (module-level `storage.*`) and `storage.shared` — no `storage.public`/MQTT-exposed scope like v1's `storage.public`.
- `time` in v3 is a full timestamp object API (`time.now()`, `time.new()`, `timestamp:is_clock_between()`, etc.), not just the two comparison functions v1 has.

## Reading Order

1. Check [api.md](./api.md) for the Lua API reference (enapter, scheduler, storage, time, json).
2. See [patterns.md](./patterns.md) for preferred coding patterns.
3. Read [gotchas.md](./gotchas.md) for troubleshooting, pitfalls, and the delta vs v1.
