# Rule Engine v3 Lua API Reference

Summary of the Rule Engine v3 Lua API. For full docs see:
- https://v3.developers.enapter.com/reference/rules/enapter
- https://v3.developers.enapter.com/reference/rules/scheduler
- https://v3.developers.enapter.com/reference/rules/storage
- https://v3.developers.enapter.com/reference/rules/time
- https://v3.developers.enapter.com/reference/rules/json

## `enapter` — Logging & Devices

- **`enapter.log(text, severity)`** — sends a log entry to Enapter EMS. `severity` is `debug`, `info`, `warning`, or `error` (default `info`).
- **`enapter.device(id)`** — returns the device with the given ID/slug, or `nil, error`.
- **`enapter.devices()`** — returns all devices at the site, or `nil, error`.

### Devices

- **`device.id`** — the device's identifier.
- **`device.online()`** — `true`/`false` if the device is currently online, or `false, error`.
- **`device.implements()`** — table of profile names the device implements (its manifest `implements` section), or `nil, error`.
- **`device.property(name)`** — current value of manifest property `name`; `nil` if never sent; `nil, error` on failure.
- **`device.properties()`** — table of all current properties, or `nil, error`.
- **`device.telemetry.now(name)`** — current value of telemetry attribute `name`; `nil` if offline/not transmitting; `nil, error` on failure.
- **`device.telemetry.avg(name, interval)`** — average of a numeric attribute over `interval`.
- **`device.telemetry.median(name, interval)`** — median of a numeric attribute over `interval`.
- **`device.telemetry.last(name, interval)`** — most recent value within `interval`, or `nil`.
- **`device.commands.execute(name, args)`** — synchronously executes a command and waits for completion; returns `response, error`.
- **`device.commands.start(name, args)`** — asynchronously starts a command; returns `execution_id, error`.
- **`device.commands.response(execution_id)`** — polls for the result of an async command; returns `response, error`, or `error == device.commands.err_not_completed` while still running.

```lua
local device, err = enapter.device("my-device")
if err ~= nil then
  enapter.log("Device not found: "..err)
  return
end

local voltage, err = device.telemetry.now("volt")
if err ~= nil then
  enapter.log("cannot read device voltage, device may be offline: "..err)
else
  enapter.log("device voltage="..tostring(voltage))
end

local resp, err = device.commands.execute("set_production_rate", { rate = 100 })
```

**Duration format**: decimal number + unit suffix, units chainable: `ns`, `us`, `ms`, `s`, `m`, `h`, `d`, `y`. Examples: `1s`, `1.5m`, `2h45m`.

## `scheduler`

- **`scheduler.add(period, fn)`** — schedules `fn` to run every `period` milliseconds; returns a `jobId`. Each call has a max runtime of 10 seconds — exceeding it terminates that call but not the scheduler. Scheduled calls execute sequentially.
- **`scheduler.remove(jobId)`** — removes a previously scheduled function.

```lua
function check_voltage()
  local device = enapter.device("AABB")
  local avg_volt = device.telemetry.avg("volt", "1m")
  enapter.log("average voltage: "..tostring(avg_volt).."V")
end

local jobId = scheduler.add(10000, check_voltage)
```

## `storage`

Two scopes, both with `write(key, value)` / `read(key)` / `remove(key)`:

- **`storage.write` / `storage.read` / `storage.remove`** — private storage, isolated to this rule. Writing `nil` deletes the key.
- **`storage.shared.write` / `storage.shared.read` / `storage.shared.remove`** — shared storage, readable/writable by all rules on the Gateway.

There is no `storage.public`/MQTT-exposed scope in v3 (unlike v1) — see [gotchas.md](./gotchas.md).

```lua
local err = storage.write("counter", 42)
local value, err = storage.read("counter")

local err = storage.shared.write("global_state", { timestamp = 123456 })
```

## `time`

Timestamp-object based API (site-timezone aware):

- **`time.now()`** — current local timestamp.
- **`time.new({year, month, day, hour, minute, second, millisecond})`** — build a timestamp; out-of-range values normalize (e.g. October 32 → November 1).
- **`time.unix(sec)`** — timestamp from Unix seconds.
- Constants: `time.MILLISECOND/SECOND/MINUTE/HOUR`, `time.MONDAY`...`time.SUNDAY`, `time.JANUARY`...`time.DECEMBER`.

Timestamp object methods:
- **`timestamp:unix()`** — Unix seconds.
- **`timestamp:day()/month()/year()/hour()/minute()/second()/millisecond()`** — date/time components.
- **`timestamp:weekday()/year_day()`** — weekday constant / day-of-year number.
- **`timestamp:add(duration)/sub(duration_or_timestamp)`** — arithmetic; `sub` between two timestamps returns milliseconds.
- **`timestamp:is_before(ts)/is_after(ts)/is_equal(ts)`** — comparisons (also usable via `<`, `>`, `==` operators).
- **`timestamp:is_clock_between(since, till)`** — clockwise "hh:mm:ss" window check, analogous to v1's `time.is_now_between`.

```lua
local ts2 = ts1:add(time.HOUR + 3 * time.MINUTE)
local in_window = time.now():is_clock_between("15:00:00", "15:05:00")
```

## `json`

- **`json.encode(value)`** — encodes a Lua value to a JSON string.
- **`json.decode(value)`** — decodes a JSON string; returns `value, err`.

```lua
local s = json.encode({ counter = 1 })       -- {"counter":1}
local v, err = json.decode('{"counter":1}')  -- v = { counter = 1 }
```
