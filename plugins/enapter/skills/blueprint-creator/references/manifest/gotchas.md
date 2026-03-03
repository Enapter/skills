# Manifest Best Practices & Troubleshooting

## Include required metrics into telemetry field

- `status` - always string, all values must be present in Lua script as well

### Never have both `status` and `state` in telemetry

If the device has operational states (e.g. `idle`, `running`, `fault`), encode them as enum values of `status` instead of a separate `state` field. Having both is redundant.

## DO NOT INCLUDE

- `alerts` field in telemetry: this field is automatically added during manifest compilation.
- `lua_api_ver_3` to `requirements`
- `vendor`

## List all alerts

The highest-level `alerts` section must list every alert name that can appear in `telemetry.alerts` and, if used, `telemetry.conn_alerts`.

## Use only known icons

There are two sources of Enapter Blueprint manifest icons:
- https://handbook.enapter.com/icons.html
- https://go.enapter.com/material-community-icons

Icons from the first group are more preferable. An icon should align with the function of the device. When adding them to manifest, add prefix `enapter-`

### Examples

```yaml
# Add an icon from Enapter icon set
# 1
icon: enapter-dryer-industrial
# 2
icon: enapter-gauge

# Add an icon from community list
icon: play-circle
```
