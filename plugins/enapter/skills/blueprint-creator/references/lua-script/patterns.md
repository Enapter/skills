# Lua Script Patterns & Use Cases

## Recommended code structure

Create only one `main.lua` file containing all device logic. However, it is acceptable to store device-specific data in a separate file.

## Reference Examples

Use ONLY blueprints with a `blueprint_spec: device/3.0` as a reference.

## `reconnect` pattern

Use it when blueprint should implement device connection logic e.g. read metrics, set device settings, run commands on device.

```lua
local client = nil
local conn_cfg = nil

function enapter.main()
  reconnect()
  configuration.after_write('connection', function()
    client = nil
    conn_cfg = nil
  end)

  scheduler.add(1000, reconnect)
  scheduler.add(30000, send_properties)
  scheduler.add(1000, send_telemetry)

  -- if applicable, register command handlers
  enapter.register_command_handler('some_device_command', cmd_some_device_command)
end

function reconnect()
  if client then
    return
  end

  if not configuration.is_all_required_set('connection') then
    return
  end

  local config, err = configuration.read('connection')
  if err ~= nil then
    enapter.log('read configuration: ' .. err, 'error')
    return
  end
  conn_cfg = config

  client, err = <appropriate comm protocol lib>.new(conn_cfg.conn_str)
  if not client then
    enapter.log('connect: client creation failed: '.. err, 'error')
    return
  end
end
```

## `send_telemetry` pattern

Steps:
1. Check `conn_cfg` exists (not configured) → send status with `not_configured` alert and return
2. Check `client` exists (disconnected) → send status with `communication_failed` alert and return
3. Read real-time data from device via appropriate protocol
4. If read fails → log error, send `conn_error` status with `communication_failed` alert, return
5. If read succeeds → populate `telemetry` table with parsed values
6. Determine device-level alerts from parsed data
7. Finalize telemetry with `status`, `alerts` (and `conn_alerts` if applicable)
8. Call `enapter.send_telemetry(telemetry)`

**Key points:**
- Always include `status` field (required in manifest)
- If any communication error occurs, set `status = 'conn_error'`
- Log errors with context (which register, which device, etc.)
- Use `conn_alerts` only when the device also has its own operational alerts — see [When to use conn_alerts](#when-to-use-conn_alerts)

```lua
function send_telemetry()
  if not conn_cfg then
    enapter.send_telemetry({ status = 'ok', alerts = { 'not_configured' } }) -- or conn_alerts
    return
  end

  if not client then
    enapter.send_telemetry({ status = 'conn_error', alerts = { 'communication_failed' } }) -- or conn_alerts
    return
  end

  local data, err = <some device client read method>
  if err then
    enapter.log('Failed to read data: ' .. err, 'error')
    enapter.send_telemetry({ status = 'conn_error', alerts = { 'communication_failed' } }) -- or conn_alerts
    return
  end

  local telemetry = {
    status = 'ok',
    alerts = {},
  }

  -- parse data according to device documentation
  -- put parsed values into telemetry table under names from manifest
  -- determine device-level alerts from parsed data

  enapter.send_telemetry(telemetry)
end
```

## `send_properties` pattern

```lua
function send_properties()
  if not client then
    return
  end

  -- read device properties (e.g. serial number, firmware version, etc.)
  -- OR send constants like vendor and model

  enapter.send_properties({
    vendor = 'Some Vendor',
    model = '...',
    serial_number = '...',
    firmware_version = '...',
  })
end
```

## Handle device commands

```lua
function cmd_some_device_command(ctx, args)
  if not args.arg_name then
    ctx.error('Missing argument: arg_name')
  end

  if not client then
    reconnect()
  end

  if not client then
    ctx.error('Device connection not initialized')
  end

  -- some command logic

  if err then
    ctx.error('Failed: ' .. tostring(err))
  else
    -- telling user how device state has changed
    ctx.log(<some msg>)
  end
end
```

## Function Ordering by Abstraction Level

- Scheduler/command handlers call functions → put them first
- Those functions call other functions → put them next
- Lowest-level utility functions → put them last
- No forward references needed (function calls come after definitions)


## When to use `conn_alerts`

`conn_alerts` is an **optional** dedicated telemetry attribute for separating connection/configuration issues from device-level operational issues.

### Decision tree

1. List all alerts the blueprint will raise
2. Classify each alert:
   - **Connection/config alert**: caused by missing configuration or failed communication with the device (e.g. `not_configured`, `communication_failed`, `modbus_error`, `http_error`, `timeout`)
   - **Operational alert**: caused by a device-level condition that exists even when communication is working (e.g. `sensor_not_connected`, `overvoltage`, `low_battery`, `door_open`, `overtemperature`, `low_pressure`)
3. Apply the rule:
   - **ALL alerts are connection/config** → use `alerts` only, do NOT declare `conn_alerts`
   - **At least ONE operational alert exists** → use both `conn_alerts` (for connection/config) and `alerts` (for operational)

### How to classify: connection vs operational

Ask: "Does this problem exist at the device level, independent of Modbus/HTTP/serial communication?"

- A sensor physically disconnected from a 1-Wire bus → **operational** (we successfully read Modbus and learned the sensor is missing)
- A Modbus timeout or connection refused → **connection** (we failed to communicate)
- Device reports overvoltage via a status register → **operational** (we read data and it says there's a problem)
- Configuration parameters not set → **connection** (we can't even attempt communication)

### No operational alerts → use `alerts` for everything:

```lua
function send_telemetry()
  if not conn_cfg then
    enapter.send_telemetry({ status = 'ok', alerts = { 'not_configured' } })
    return
  end

  if not client then
    enapter.send_telemetry({ status = 'conn_error', alerts = { 'communication_failed' } })
    return
  end

  -- read and send device data normally
end
```

### Device has operational alerts → use both `alerts` and `conn_alerts`:

```lua
function send_telemetry()
  if not conn_cfg then
    enapter.send_telemetry({ status = 'ok', conn_alerts = { 'not_configured' } })
    return
  end

  if not client then
    enapter.send_telemetry({ status = 'conn_error', conn_alerts = { 'communication_failed' }, alerts = nil })
    return
  end

  local data, err = client:read_holdings(conn_cfg.address, 0, 2, 1000)
  if err then
    enapter.log('Failed to read holdings: ' .. err, 'error')
    enapter.send_telemetry({ status = 'conn_error', conn_alerts = { 'communication_failed' }, alerts = nil })
    return
  end

  -- parse device-level alerts from data
  local alerts = {}
  -- ...

  enapter.send_telemetry({
    status      = #alerts > 0 and 'error' or 'ok',
    alerts      = alerts,
    conn_alerts = {},
  })
end
```

### Semantics of `alerts` when `conn_alerts` is active

- `alerts = nil` → device state is **unknown** (can't communicate, so we don't know if device has operational issues)
- `alerts = {}` → device has **no** operational issues (communication succeeded, device is healthy)

When `conn_alerts` is active (communication failed), always send `alerts = nil`, not `alerts = {}`.
