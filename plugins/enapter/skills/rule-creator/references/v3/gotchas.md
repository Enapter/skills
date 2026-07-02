# Rule Engine v3 Gotchas

## Nothing runs without `scheduler.add`

Unlike v1 (whole script re-runs each evaluation), a v3 rule's logic only executes if registered via `scheduler.add`. Top-level code outside a scheduled function runs once at rule load — don't put per-cycle logic there.

```lua
-- BAD: only runs once, ever, at rule load
local device = enapter.device("AABB")
if device.telemetry.now("volt") > 50 then device.commands.execute("stop") end

-- GOOD
function check()
  local device, err = enapter.device("AABB")
  if err ~= nil then return end
  local voltage = device.telemetry.now("volt")
  if voltage and voltage > 50 then device.commands.execute("stop") end
end
scheduler.add(10000, check)
```

## Scheduled functions have a 10-second budget

If a scheduled function exceeds 10 seconds, that call is terminated — the scheduler itself keeps running. Don't do slow/blocking work (long polling loops, large batch device iteration) inside a single scheduled callback; split it across ticks or use the async command pattern (`device.commands.start` + `device.commands.response`).

## No `storage.public` — no built-in MQTT exposure

v1's `storage.public` (readable/writable via Public MQTT for external configuration) has no v3 equivalent in this API. If a v3 rule needs externally adjustable parameters, that mechanism must come from elsewhere (e.g. device configuration via a blueprint) — don't assume `storage.public` exists in v3.

## Telemetry/property reads return `nil` plus an error

Always check both: a `nil` value can mean "device offline/hasn't sent yet" (no error) or a real failure (error set). Treat both cases as "don't act on this data."

```lua
local voltage, err = device.telemetry.now("volt")
if err ~= nil then
  enapter.log("cannot read device voltage, device may be offline: "..err)
  return
end
if voltage == nil then
  return -- offline / not yet transmitted, not necessarily an error
end
```

## `device.commands.execute` blocks; `device.commands.start` doesn't

`execute` waits synchronously for the command to finish — fine for quick commands, but combined with the 10-second scheduler budget, a slow command can get your callback killed mid-flight with unclear device state. For anything that might be slow, use `start`/`response` polling instead.

## Porting a rule from v1 to v3

There is no automatic migration — the entrypoint model, device object API, and storage scopes all differ. When porting: wrap the logic in a `scheduler.add`-registered function, replace `time.is_now_between(since, till, TIMEZONE)` with `time.now():is_clock_between(since, till)`, and re-check whether the rule relied on `storage.public` (which has no v3 replacement).
