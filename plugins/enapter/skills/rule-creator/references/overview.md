# Enapter Rule Engine Overview

## What Is a Rule?

Enapter Gateway is bundled with a powerful automation feature — Rule Engine. This functionality empowers users to personalize the behavior of their system according to their specific requirements or objectives. Rules can be used universally regardless of the type of your system: automate an energy system or make home appliances smarter, both are equally valid.

A **rule** is a Lua script that defines this automation behavior. It runs on the Gateway, reads device telemetry/properties, and reacts by scheduling checks, executing device commands, or persisting state.

## Rule Engine Versions

| | Rule Engine v1 | Rule Engine v3 |
|---|---|---|
| Runs on | Enapter Gateway 2.x.x, Enapter Gateway 3.x.x | Enapter Gateway 3.x.x |
| Reference docs | developers.enapter.com/docs/reference/rules/ | v3.developers.enapter.com/reference/rules/ |

v1 and v3 are **not** API-compatible. Always confirm the target Rule Engine version before writing or porting a rule — see [v1/README.md](./v1/README.md) or [v3/README.md](./v3/README.md).

On Gateway 3.x.x, both versions run, so default to v3 for new rules unless the user is unsure — v1 is mainly for rules carried over unchanged from a Gateway 2.x.x deployment.

## Use Cases

These are real Enapter automation guides (Rule Engine v1). Use them as reference patterns when a new rule request resembles one of these problems:

- [Automatic Dryer Control](https://developers.enapter.com/docs/guides/automation/automatic-dryer-control) — start/stop a dryer based on whether any connected electrolyser is running.
- [Electrolyser Production Rate Control (PID)](https://developers.enapter.com/docs/guides/automation/electrolyser-production-rate-control-pid) — PID-regulate electrolyser output pressure to reduce start/stop cycling.
- [Electrolysers Group Control](https://developers.enapter.com/docs/guides/automation/electrolysers-group-control) — control multiple stacked electrolysers as one unit via aggregate power/production targets.
- [Load Control Based on Excess Renewable Power](https://developers.enapter.com/docs/guides/automation/load-control-based-on-excess-renewable-power) — run a controllable load (e.g. pool pump) only when there's spare PV power and sufficient battery charge, using a state-machine pattern.
- [Time-Based Electrolysers Control](https://developers.enapter.com/docs/guides/automation/time-based-electrolysers-control) — run electrolysers on a fixed daily time window.

See [v1/patterns.md](./v1/patterns.md) for the Lua patterns behind these use cases.
