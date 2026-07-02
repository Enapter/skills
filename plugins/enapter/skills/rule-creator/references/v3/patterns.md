# Rule Engine v3 Patterns

## Periodic check via scheduler

Register the rule's logic as a scheduled callback instead of relying on implicit re-execution. Mirrors the `reconnect`/`scheduler.add` structure used in Blueprint v3 Lua scripts.

```lua
function check_and_act()
  local device, err = enapter.device("AABB")
  if err ~= nil then
    enapter.log("device lookup failed: "..err, "error")
    return
  end

  local voltage, err = device.telemetry.now("volt")
  if err ~= nil or voltage == nil then
    enapter.log("cannot read voltage, device may be offline: "..tostring(err), "error")
    return
  end

  if voltage > 50 then
    device.commands.execute("stop")
  end
end

scheduler.add(10000, check_and_act)
```

## Time-window control with timestamp objects

Use `time.now():is_clock_between(since, till)` instead of v1's `time.is_now_between(since, till, TIMEZONE)` — timezone is implicit in `time.now()`.

```lua
function control_electrolysers()
  local in_window = time.now():is_clock_between("15:05:00", "16:05:00")
  local device, err = enapter.device("EL_ID")
  if err ~= nil then
    enapter.log("device lookup failed: "..err, "error")
    return
  end

  local status = device.property("status")
  if in_window and status == "idle" then
    device.commands.execute("start")
  elseif not in_window and (status == "steady" or status == "standby") then
    device.commands.execute("stop")
  end
end

scheduler.add(60000, control_electrolysers)
```

## Async command with polling

Use `device.commands.start` + `device.commands.response` when you don't want to block the scheduled callback waiting for a slow command to finish.

```lua
local execution_id

function start_command()
  local id, err = device.commands.start("set_production_rate", { rate = 100 })
  if err ~= nil then
    enapter.log("failed to start command: "..err, "error")
    return
  end
  execution_id = id
end

function poll_command()
  if not execution_id then return end
  local resp, err = device.commands.response(execution_id)
  if err == device.commands.err_not_completed then
    return -- still running, check again next tick
  elseif err ~= nil then
    enapter.log("command failed: "..err, "error")
  else
    enapter.log("command completed: "..inspect(resp))
  end
  execution_id = nil
end

scheduler.add(30000, poll_command)
```

## Cross-rule shared state

Use `storage.shared` (not private `storage`) when multiple rules need to coordinate off the same state, e.g. one rule computes a target and another rule executes it.

```lua
local err = storage.shared.write("target_power", 5000)
-- in another rule:
local target, err = storage.shared.read("target_power")
```
