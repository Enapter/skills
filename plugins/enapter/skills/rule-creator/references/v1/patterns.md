# Rule Engine v1 Patterns & Use Cases

## Time-window control

Gate device commands on a daily clock window, driven by `time.is_now_between` + `TIMEZONE`. Only issue a command if the device is in a state where that command is valid.

```lua
local electrolysers = { enapter.device("ID1"), enapter.device("ID2") }

if time.is_now_between('15:05', '16:05', TIMEZONE) then
  for _, el in pairs(electrolysers) do
    local state = el.telemetry.now("status")
    if state == "idle" then
      el.commands.execute("start")
    end
  end
else
  for _, el in pairs(electrolysers) do
    local state = el.telemetry.now("status")
    if state == "steady" or state == "standby" then
      el.commands.execute("stop")
    end
  end
end
```

Source: [Time-Based Electrolysers Control](https://developers.enapter.com/docs/guides/automation/time-based-electrolysers-control).

## Interdependent device control

Turn one device on/off based on the aggregate state of a group of other devices (e.g. dryer follows electrolysers). When the domain-specific helper exists, prefer it over hand-rolled polling:

```lua
electrolysers.control_dryer({
  dryer = 'FAB1D8F747BCF71E48E2FBB6DDEDAFCF',
  electrolysers = {
    '60570E9A0D53B0C3A24D450A11A0B28D',
    '0A8D26ABD5731E85F1A44B749ED0B09F',
  }
})
```

Source: [Automatic Dryer Control](https://developers.enapter.com/docs/guides/automation/automatic-dryer-control).

## PID-style regulation

Use a PID controller helper to smoothly regulate a numeric setpoint (e.g. pressure) instead of hard on/off thresholds, to avoid excessive cycling. Expose tuning parameters via `storage.public` so they can be adjusted over MQTT without redeploying the rule.

```lua
electrolysers.pid_output_pressure_manager({
  electrolysers = { 'ID1', 'ID2' },
  dryer = 'OPTIONAL_ID',       -- measure pressure at dryer if present, else at electrolyser outlet
  p = 2.0, i = 0.001, d = 1.0, -- tune per hardware; these are starting points, not universal defaults
  target_pressure = 30,
})
```

Source: [Electrolyser Production Rate Control (PID)](https://developers.enapter.com/docs/guides/automation/electrolyser-production-rate-control-pid).

## Group control via aggregate power

Manage several devices as one unit by computing a single target (power or production rate) and letting a group-control helper distribute it.

```lua
local power_manager = electrolysers.power_manager({ 'ID1', 'ID2', 'ID3' })

local desired_power_usage = storage.public.read('electrolysers_power')
if desired_power_usage then
  power_manager:set_total_power(tonumber(desired_power_usage))
end

-- or derive power from a production-rate target:
-- desired_power_usage = target_production / max_production * max_power
```

Set power to `0` to stop all units in the group; use a large value (e.g. `100000000`) to request maximum output. Requires Public MQTT enabled on the Gateway. Values read from `storage.public` are strings — always `tonumber()` them.

Source: [Electrolysers Group Control](https://developers.enapter.com/docs/guides/automation/electrolysers-group-control).

## State-machine pattern for flapping-prone conditions

When a condition can rapidly flip (e.g. available solar power crossing a threshold), model the rule as an explicit state machine with a grace period before switching states, instead of reacting to every telemetry sample.

```lua
local pump = enapter.device("PUMP_ID")

controller("pool_pump", { initial = "no_pv_power" })
  :state("no_pv_power", function(self)
    pump.commands.execute("switch1_open")
    local pv_power = solar.telemetry.now("power")
    local soc = battery.telemetry.now("soc")
    if pv_power and pv_power > 2000 and soc and soc > 85 then
      self:next_state("available_pv_power")
    end
  end)
  :state("available_pv_power", function(self)
    pump.commands.execute("switch1_close")
    local pv_power = solar.telemetry.now("power")
    local soc = battery.telemetry.now("soc")
    if self:time_in_state() > 15 * 60 and (not pv_power or pv_power <= 2000 or not soc or soc <= 85) then
      self:next_state("no_pv_power")
    end
  end)
```

`switch1` is the second physical relay — switch indexing starts at 0. The 15-minute grace period (`self:time_in_state()`) prevents flapping when power hovers near the threshold.

Source: [Load Control Based on Excess Renewable Power](https://developers.enapter.com/docs/guides/automation/load-control-based-on-excess-renewable-power).
