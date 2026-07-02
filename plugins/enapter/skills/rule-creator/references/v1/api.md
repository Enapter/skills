# Rule Engine v1 Lua API Reference

Summary of the Rule Engine v1 Lua API. For full docs see:
- https://developers.enapter.com/docs/reference/rules/enapter
- https://developers.enapter.com/docs/reference/rules/devices
- https://developers.enapter.com/docs/reference/rules/lua_extensions
- https://developers.enapter.com/docs/reference/rules/constants
- https://developers.enapter.com/docs/reference/rules/json
- https://developers.enapter.com/docs/reference/rules/storage
- https://developers.enapter.com/docs/reference/rules/time

## `enapter` — Logging

- **`enapter.log(text, severity)`** — sends a log entry visible in the Rules Web IDE. `severity` is `debug`, `info`, `warning`, or `error` (default `info`).

```lua
enapter.log("Reading data failed: "..err, "error")
```

## Devices

- **`enapter.devices()`** — returns all devices available on the Gateway (Gateway v2.1.1+), as a table of device objects.
- **`enapter.device(id)`** — returns the device with the given ID, or `nil, error`.
- **`device.id`** — the device's identifier.
- **`device.properties`** — table of the device's latest manifest-declared properties.
- **`device.telemetry.now(name)`** — current value of telemetry attribute `name`, or `nil` if offline/unavailable.
- **`device.telemetry.avg(name, interval)`** — average of a numeric telemetry attribute over `interval` (e.g. `"2m"`).
- **`device.telemetry.last(name, interval)`** — most recent value transmitted within `interval`, or `nil`.
- **`device.commands.execute(name, args)`** — executes a device command declared in that device's manifest; execution is asynchronous, so verify success by polling telemetry afterward.

```lua
local devices = enapter.devices()
for _, device in pairs(devices) do
  if device.properties.model == "EL40" then
    enapter.log("Enapter EL4.0: "..device.id)
  end
end

local device, err = enapter.device("AABB")
if not device then
  enapter.log("Device not found: "..err)
end

local voltage, err = device.telemetry.now("volt")
device.commands.execute("set_production_rate", { rate = 100 })
```

**Duration format** for `interval` arguments: `Xu` where `X` is an integer and `u` is `s` (seconds), `m` (minutes), or `h` (hours). Examples: `15s`, `2m`, `1h`.

## Lua Extensions

- **`table.contains(t, element)`** — returns `true`/`false` if `element` is present in table `t`.
- **`inspect(v, options)`** — returns a verbose string representation of any Lua value, useful for logging tables.

```lua
enapter.log(inspect({1, 2, 3}))          -- { 1, 2, 3 }
local found = table.contains({1,3,4}, 4) -- true
```

## Constants

- **`RULE_ID`** — UUID string uniquely identifying the current rule; use to namespace storage keys.
- **`TIMEZONE`** — numeric offset in seconds from UTC for the rule's site (e.g. `UTC-02:00` → `-7200`); pass to `time.*` functions.

```lua
storage.shared.write(RULE_ID..'-key', '1')
local in_window = time.is_now_between('02:00', '03:00', TIMEZONE)
```

## `json`

- **`json.encode(value)`** — encodes a Lua string/table/number to a JSON string.
- **`json.decode(value)`** — decodes a JSON string; returns `value, err` (err is `nil` on success).

```lua
local s = json.encode({ counter = 1 })      -- {"counter":1}
local v, err = json.decode('{"counter":1}') -- v = { counter = 1 }
```

## `storage`

Three key/value stores, all `write(key, value)` / `read(key)`:

- **`storage.namespaced`** — scoped to a single rule; use for local state between rule evaluations.
- **`storage.shared`** — scoped to the Gateway, readable/writable by all rules; use for cross-rule state.
- **`storage.public`** — exposed via the Gateway's Public MQTT API; use to let external systems configure/read rule parameters at runtime (requires Public MQTT enabled on the Gateway).

```lua
local err = storage.namespaced.write("counter", 42)
local value, err = storage.namespaced.read("counter")

local desired = storage.public.read('electrolysers_power')
if desired then
  power_manager:set_total_power(tonumber(desired))
end
```

## `time`

- **`time.is_between(timestamp, since, till, timezone)`** — is a UNIX `timestamp` within the clockwise `since`–`till` window ("hh:mm")?
- **`time.is_now_between(since, till, timezone)`** — same, but against the current time (no explicit timestamp needed).

Both treat the interval as clockwise, so a window like `'22:00'`–`'06:00'` correctly spans midnight. Always pass the `TIMEZONE` constant unless you have a specific reason to use a different offset.

```lua
if time.is_now_between('15:05', '16:05', TIMEZONE) then
  start_electrolysers(electrolysers)
else
  stop_electrolysers(electrolysers)
end
```
