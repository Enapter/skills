# Rule Engine v1 Gotchas

## No `enapter.main()` entrypoint

Unlike Blueprint Lua scripts, a v1 rule has no scheduler-driven lifecycle or `enapter.main()`. The whole script body executes on each rule evaluation. Don't write module-level "run once" setup expecting it to persist across evaluations — persist state via `storage.namespaced`/`storage.shared` instead.

## Always check telemetry for `nil`

`device.telemetry.now/avg/last` return `nil` when the device is offline or hasn't transmitted a value. Using a `nil` value directly in arithmetic or a command argument will error the rule.

```lua
-- BAD: crashes if device is offline
local voltage = device.telemetry.now("volt")
if voltage > 50 then ... end

-- GOOD
local voltage, err = device.telemetry.now("volt")
if voltage == nil then
  enapter.log("cannot read voltage: "..tostring(err), "error")
  return
end
if voltage > 50 then ... end
```

## `storage.public` values are always strings

Values read back from `storage.public.read()` (and any MQTT-set value) come back as strings, even if written as numbers. Always `tonumber()` before doing math or comparisons.

## Commands are asynchronous

`device.commands.execute()` does not block until the device finishes acting — it only confirms the command was accepted. Verify the effect by polling telemetry on a subsequent rule evaluation, not by assuming state changed immediately after the call.

## Only call commands the device's manifest declares

A rule can only execute commands (and read telemetry/properties) that the target device's blueprint manifest actually defines. If a command name or argument is wrong, `device.commands.execute` returns an error — check the device's manifest via the **blueprint-creator** skill if unsure what's available.

## Use `TIMEZONE`, not a hardcoded offset

Hardcoding a UTC offset breaks when a rule is reused across sites in different timezones. Always pass the `TIMEZONE` constant to `time.is_now_between`/`time.is_between`.

## Time windows are clockwise, not numeric-range

`time.is_now_between('22:00', '06:00', TIMEZONE)` correctly matches late evening through early morning because the interval is clockwise. Don't assume it behaves like `since < now < till` numeric comparison.
