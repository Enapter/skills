# Devices in Rules

Use this reference when a rule needs to read from or control a device.

## Overview

A rule can act on two kinds of devices:

1. **Native Enapter devices** (electrolysers, dryers, water tanks) — first-class devices already integrated into Enapter EMS.
2. **Third-party devices integrated via an Enapter Blueprint** — any device someone has connected to Enapter EMS by writing a Blueprint.

From a rule's point of view, both look the same: a device with `telemetry`, `properties`, and `commands`, looked up via `enapter.device(id)` / `enapter.devices()`. See [v1/api.md](../v1/api.md#devices) or [v3/api.md](../v3/api.md#devices) for the exact API.

## What a Blueprint Exposes

An **Enapter Blueprint** (or just "blueprint") describes a device's available telemetry, properties, and commands, and defines the device's own behavior via its own Lua script (separate from any rule). A rule can only read the telemetry/properties and execute the commands that the device's blueprint manifest declares — nothing more.

Before writing a rule against a specific device:
- Check the device's manifest (`manifest.yml`) for the exact telemetry attribute names, property names, and command names/arguments it exposes.
- If you need to write, read, or modify a device's own blueprint (manifest + Lua script) — as opposed to a rule automating across devices — use the **blueprint-creator** skill instead.

## Core Concepts

- Device IDs are how rules address specific devices. Look them up via `enapter.devices()` or the Enapter UI.
- Telemetry reads can return `nil` if the device is offline or hasn't transmitted a value yet — always check for `nil`/error before using a value.
- Command execution is how a rule changes device state; only use command names and argument shapes declared in that device's manifest.
