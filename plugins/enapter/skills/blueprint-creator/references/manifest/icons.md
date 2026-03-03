# Enapter Icon Set Reference

Source: https://handbook.enapter.com/icons.html
License: CC 4.0

There are **91 icons** in the Enapter icon set. All are used in `manifest.yml` as:

```yaml
icon: enapter-<name>
```

For example: `icon: enapter-ats` or `icon: enapter-power-meter`.

> **Also allowed**: icons from the Material Community set at
> https://static.enapter.com/rn/icons/material-community.html
> (used as-is, without the `enapter-` prefix).
> Prefer the Enapter set when a matching icon exists.

---

## Icon Selection Workflow

When writing a manifest, **always** follow these steps for the `icon` field:

1. Identify the device type from the device name / description / category.
2. Find the best-matching icon from the table below.
3. If **one clear match** exists → use it directly.
4. If **multiple plausible options** exist → present them to the user with preview URLs and ask them to pick. Use this format:

```
Which icon fits your device best?

• enapter-ats             → https://static.enapter.com/enapter-icons/enapter-ats.png
• enapter-electrical-grid → https://static.enapter.com/enapter-icons/enapter-electrical-grid.png
• enapter-power-meter     → https://static.enapter.com/enapter-icons/enapter-power-meter.png
```

5. If **no good match** exists → fall back to a generic icon (`enapter-module-din-1`, `enapter-plc`, or a Material Community icon) and note this to the user.

---

## Icons by Category

### ⚡ Power & Grid

| Icon name           | Manifest value              | Preview URL                                                            |
| ------------------- | --------------------------- | ---------------------------------------------------------------------- |
| `ats`               | `enapter-ats`               | https://static.enapter.com/enapter-icons/enapter-ats.png               |
| `electrical-grid`   | `enapter-electrical-grid`   | https://static.enapter.com/enapter-icons/enapter-electrical-grid.png   |
| `power-meter`       | `enapter-power-meter`       | https://static.enapter.com/enapter-icons/enapter-power-meter.png       |
| `power-supply-unit` | `enapter-power-supply-unit` | https://static.enapter.com/enapter-icons/enapter-power-supply-unit.png |
| `load`              | `enapter-load`              | https://static.enapter.com/enapter-icons/enapter-load.png              |
| `light-switch`      | `enapter-light-switch`      | https://static.enapter.com/enapter-icons/enapter-light-switch.png      |
| `dimmer`            | `enapter-dimmer`            | https://static.enapter.com/enapter-icons/enapter-dimmer.png            |

### 🔋 Battery & Storage

| Icon name                       | Manifest value                          | Preview URL                                                                        |
| ------------------------------- | --------------------------------------- | ---------------------------------------------------------------------------------- |
| `battery-storage`               | `enapter-battery-storage`               | https://static.enapter.com/enapter-icons/enapter-battery-storage.png               |
| `battery-energy-storage-system` | `enapter-battery-energy-storage-system` | https://static.enapter.com/enapter-icons/enapter-battery-energy-storage-system.png |
| `wall-battery-storage`          | `enapter-wall-battery-storage`          | https://static.enapter.com/enapter-icons/enapter-wall-battery-storage.png          |
| `energy-storage`                | `enapter-energy-storage`                | https://static.enapter.com/enapter-icons/enapter-energy-storage.png                |
| `inverter-battery`              | `enapter-inverter-battery`              | https://static.enapter.com/enapter-icons/enapter-inverter-battery.png              |

### ☀️ Solar & Renewables

| Icon name                | Manifest value                   | Preview URL                                                                 |
| ------------------------ | -------------------------------- | --------------------------------------------------------------------------- |
| `solar-panel`            | `enapter-solar-panel`            | https://static.enapter.com/enapter-icons/enapter-solar-panel.png            |
| `solar-inverter`         | `enapter-solar-inverter`         | https://static.enapter.com/enapter-icons/enapter-solar-inverter.png         |
| `inverter-solar`         | `enapter-inverter-solar`         | https://static.enapter.com/enapter-icons/enapter-inverter-solar.png         |
| `inverter-parallel-mode` | `enapter-inverter-parallel-mode` | https://static.enapter.com/enapter-icons/enapter-inverter-parallel-mode.png |
| `vacuum-solar-collector` | `enapter-vacuum-solar-collector` | https://static.enapter.com/enapter-icons/enapter-vacuum-solar-collector.png |
| `wind-turbine`           | `enapter-wind-turbine`           | https://static.enapter.com/enapter-icons/enapter-wind-turbine.png           |
| `hydroelectric-dam`      | `enapter-hydroelectric-dam`      | https://static.enapter.com/enapter-icons/enapter-hydroelectric-dam.png      |
| `irradiance-sensor`      | `enapter-irradiance-sensor`      | https://static.enapter.com/enapter-icons/enapter-irradiance-sensor.png      |

### 💧 Hydrogen

| Icon name                   | Manifest value                      | Preview URL                                                                    |
| --------------------------- | ----------------------------------- | ------------------------------------------------------------------------------ |
| `electrolyser`              | `enapter-electrolyser`              | https://static.enapter.com/enapter-icons/enapter-electrolyser.png              |
| `electrolyser-pem`          | `enapter-electrolyser-pem`          | https://static.enapter.com/enapter-icons/enapter-electrolyser-pem.png          |
| `electrolyser-alkaline`     | `enapter-electrolyser-alkaline`     | https://static.enapter.com/enapter-icons/enapter-electrolyser-alkaline.png     |
| `electrolyser-flex`         | `enapter-electrolyser-flex`         | https://static.enapter.com/enapter-icons/enapter-electrolyser-flex.png         |
| `electrolyser-nexus`        | `enapter-electrolyser-nexus`        | https://static.enapter.com/enapter-icons/enapter-electrolyser-nexus.png        |
| `electrolyser-nexus-string` | `enapter-electrolyser-nexus-string` | https://static.enapter.com/enapter-icons/enapter-electrolyser-nexus-string.png |
| `electrolyser21`            | `enapter-electrolyser21`            | https://static.enapter.com/enapter-icons/enapter-electrolyser21.png            |
| `stack-aem`                 | `enapter-stack-aem`                 | https://static.enapter.com/enapter-icons/enapter-stack-aem.png                 |
| `stack-pem`                 | `enapter-stack-pem`                 | https://static.enapter.com/enapter-icons/enapter-stack-pem.png                 |
| `hydrogen-storage`          | `enapter-hydrogen-storage`          | https://static.enapter.com/enapter-icons/enapter-hydrogen-storage.png          |
| `hydrogen-sensor`           | `enapter-hydrogen-sensor`           | https://static.enapter.com/enapter-icons/enapter-hydrogen-sensor.png           |
| `filling-station`           | `enapter-filling-station`           | https://static.enapter.com/enapter-icons/enapter-filling-station.png           |
| `fuel-cell`                 | `enapter-fuel-cell`                 | https://static.enapter.com/enapter-icons/enapter-fuel-cell.png                 |
| `gas-pipeline`              | `enapter-gas-pipeline`              | https://static.enapter.com/enapter-icons/enapter-gas-pipeline.png              |
| `gas-transport`             | `enapter-gas-transport`             | https://static.enapter.com/enapter-icons/enapter-gas-transport.png             |

### 🌡️ Sensors

| Icon name         | Manifest value            | Preview URL                                                          |
| ----------------- | ------------------------- | -------------------------------------------------------------------- |
| `gauge`           | `enapter-gauge`           | https://static.enapter.com/enapter-icons/enapter-gauge.png           |
| `gauge-2`         | `enapter-gauge-2`         | https://static.enapter.com/enapter-icons/enapter-gauge-2.png         |
| `climate-sensor`  | `enapter-climate-sensor`  | https://static.enapter.com/enapter-icons/enapter-climate-sensor.png  |
| `dewpoint-sensor` | `enapter-dewpoint-sensor` | https://static.enapter.com/enapter-icons/enapter-dewpoint-sensor.png |
| `gas-sensor`      | `enapter-gas-sensor`      | https://static.enapter.com/enapter-icons/enapter-gas-sensor.png      |
| `gas-sensor-2`    | `enapter-gas-sensor-2`    | https://static.enapter.com/enapter-icons/enapter-gas-sensor-2.png    |
| `water-sensor`    | `enapter-water-sensor`    | https://static.enapter.com/enapter-icons/enapter-water-sensor.png    |
| `alarm-sensor`    | `enapter-alarm-sensor`    | https://static.enapter.com/enapter-icons/enapter-alarm-sensor.png    |

### 🏭 Industrial & Control

| Icon name             | Manifest value                | Preview URL                                                              |
| --------------------- | ----------------------------- | ------------------------------------------------------------------------ |
| `plc`                 | `enapter-plc`                 | https://static.enapter.com/enapter-icons/enapter-plc.png                 |
| `motor-controller`    | `enapter-motor-controller`    | https://static.enapter.com/enapter-icons/enapter-motor-controller.png    |
| `valve`               | `enapter-valve`               | https://static.enapter.com/enapter-icons/enapter-valve.png               |
| `pump`                | `enapter-pump`                | https://static.enapter.com/enapter-icons/enapter-pump.png                |
| `compressor`          | `enapter-compressor`          | https://static.enapter.com/enapter-icons/enapter-compressor.png          |
| `factory`             | `enapter-factory`             | https://static.enapter.com/enapter-icons/enapter-factory.png             |
| `industry`            | `enapter-industry`            | https://static.enapter.com/enapter-icons/enapter-industry.png            |
| `chp-plant`           | `enapter-chp-plant`           | https://static.enapter.com/enapter-icons/enapter-chp-plant.png           |
| `nuclear-power-plant` | `enapter-nuclear-power-plant` | https://static.enapter.com/enapter-icons/enapter-nuclear-power-plant.png |
| `thermal-station`     | `enapter-thermal-station`     | https://static.enapter.com/enapter-icons/enapter-thermal-station.png     |
| `oil-well`            | `enapter-oil-well`            | https://static.enapter.com/enapter-icons/enapter-oil-well.png            |
| `diesel-generator`    | `enapter-diesel-generator`    | https://static.enapter.com/enapter-icons/enapter-diesel-generator.png    |
| `dryer-industrial`    | `enapter-dryer-industrial`    | https://static.enapter.com/enapter-icons/enapter-dryer-industrial.png    |

### 🔌 Networking & Modules

| Icon name            | Manifest value               | Preview URL                                                             |
| -------------------- | ---------------------------- | ----------------------------------------------------------------------- |
| `iot-gateway`        | `enapter-iot-gateway`        | https://static.enapter.com/enapter-icons/enapter-iot-gateway.png        |
| `gateway-industrial` | `enapter-gateway-industrial` | https://static.enapter.com/enapter-icons/enapter-gateway-industrial.png |
| `network-switch`     | `enapter-network-switch`     | https://static.enapter.com/enapter-icons/enapter-network-switch.png     |
| `router-wifi`        | `enapter-router-wifi`        | https://static.enapter.com/enapter-icons/enapter-router-wifi.png        |
| `module-din-1`       | `enapter-module-din-1`       | https://static.enapter.com/enapter-icons/enapter-module-din-1.png       |
| `module-din-2`       | `enapter-module-din-2`       | https://static.enapter.com/enapter-icons/enapter-module-din-2.png       |
| `module-din-3`       | `enapter-module-din-3`       | https://static.enapter.com/enapter-icons/enapter-module-din-3.png       |
| `ucm-kit`            | `enapter-ucm-kit`            | https://static.enapter.com/enapter-icons/enapter-ucm-kit.png            |
| `microchip`          | `enapter-microchip`          | https://static.enapter.com/enapter-icons/enapter-microchip.png          |
| `multicore`          | `enapter-multicore`          | https://static.enapter.com/enapter-icons/enapter-multicore.png          |
| `multicore-string`   | `enapter-multicore-string`   | https://static.enapter.com/enapter-icons/enapter-multicore-string.png   |
| `cloud`              | `enapter-cloud`              | https://static.enapter.com/enapter-icons/enapter-cloud.png              |
| `data-storage`       | `enapter-data-storage`       | https://static.enapter.com/enapter-icons/enapter-data-storage.png       |
| `data-warehouse`     | `enapter-data-warehouse`     | https://static.enapter.com/enapter-icons/enapter-data-warehouse.png     |
| `brain`              | `enapter-brain`              | https://static.enapter.com/enapter-icons/enapter-brain.png              |
| `laptop`             | `enapter-laptop`             | https://static.enapter.com/enapter-icons/enapter-laptop.png             |
| `mobile-phone`       | `enapter-mobile-phone`       | https://static.enapter.com/enapter-icons/enapter-mobile-phone.png       |

### 🚗 EV & Transport

| Icon name         | Manifest value            | Preview URL                                                          |
| ----------------- | ------------------------- | -------------------------------------------------------------------- |
| `car-charger`     | `enapter-car-charger`     | https://static.enapter.com/enapter-icons/enapter-car-charger.png     |
| `e-truck-charger` | `enapter-e-truck-charger` | https://static.enapter.com/enapter-icons/enapter-e-truck-charger.png |
| `gas-flow-meter`  | `enapter-gas-flow-meter`  | https://static.enapter.com/enapter-icons/enapter-gas-flow-meter.png  |

### 🌊 Water & HVAC

| Icon name          | Manifest value             | Preview URL                                                           |
| ------------------ | -------------------------- | --------------------------------------------------------------------- |
| `water-tank`       | `enapter-water-tank`       | https://static.enapter.com/enapter-icons/enapter-water-tank.png       |
| `warm-water-tank`  | `enapter-warm-water-tank`  | https://static.enapter.com/enapter-icons/enapter-warm-water-tank.png  |
| `water-filter`     | `enapter-water-filter`     | https://static.enapter.com/enapter-icons/enapter-water-filter.png     |
| `gas-boiler`       | `enapter-gas-boiler`       | https://static.enapter.com/enapter-icons/enapter-gas-boiler.png       |
| `heater`           | `enapter-heater`           | https://static.enapter.com/enapter-icons/enapter-heater.png           |
| `air-conditioner`  | `enapter-air-conditioner`  | https://static.enapter.com/enapter-icons/enapter-air-conditioner.png  |
| `vent`             | `enapter-vent`             | https://static.enapter.com/enapter-icons/enapter-vent.png             |
| `vent-recuperator` | `enapter-vent-recuperator` | https://static.enapter.com/enapter-icons/enapter-vent-recuperator.png |
| `dryer`            | `enapter-dryer`            | https://static.enapter.com/enapter-icons/enapter-dryer.png            |

### 🏠 Buildings & Infrastructure

| Icon name         | Manifest value            | Preview URL                                                          |
| ----------------- | ------------------------- | -------------------------------------------------------------------- |
| `home`            | `enapter-home`            | https://static.enapter.com/enapter-icons/enapter-home.png            |
| `house-gate`      | `enapter-house-gate`      | https://static.enapter.com/enapter-icons/enapter-house-gate.png      |
| `office`          | `enapter-office`          | https://static.enapter.com/enapter-icons/enapter-office.png          |
| `warehouse`       | `enapter-warehouse`       | https://static.enapter.com/enapter-icons/enapter-warehouse.png       |
| `telecom-tower`   | `enapter-telecom-tower`   | https://static.enapter.com/enapter-icons/enapter-telecom-tower.png   |
| `security-camera` | `enapter-security-camera` | https://static.enapter.com/enapter-icons/enapter-security-camera.png |

---

## Quick Lookup by Device Type

Use this as a fast shortcut before reading the full table:

| Device type                      | Recommended icon            |
| -------------------------------- | --------------------------- |
| ATS / automatic transfer switch  | `enapter-ats`               |
| Battery / BMS                    | `enapter-battery-storage`   |
| Battery inverter                 | `enapter-inverter-battery`  |
| Boiler / hot water               | `enapter-gas-boiler`        |
| Climate / temperature / humidity | `enapter-climate-sensor`    |
| Cloud service / API connector    | `enapter-cloud`             |
| CHP / co-generation              | `enapter-chp-plant`         |
| Compressor                       | `enapter-compressor`        |
| Data logger / historian          | `enapter-data-warehouse`    |
| Diesel generator / genset        | `enapter-diesel-generator`  |
| Dew point sensor                 | `enapter-dewpoint-sensor`   |
| Dryer (industrial)               | `enapter-dryer-industrial`  |
| Electrolyser (generic)           | `enapter-electrolyser`      |
| EV charger                       | `enapter-car-charger`       |
| Flow meter (gas)                 | `enapter-gas-flow-meter`    |
| Fuel cell                        | `enapter-fuel-cell`         |
| Gas / H₂ sensor                  | `enapter-gas-sensor`        |
| Gateway / IoT hub                | `enapter-iot-gateway`       |
| Grid / mains connection          | `enapter-electrical-grid`   |
| HVAC / air handling              | `enapter-air-conditioner`   |
| Hydrogen storage / tank          | `enapter-hydrogen-storage`  |
| Inverter (solar)                 | `enapter-solar-inverter`    |
| Irradiance sensor                | `enapter-irradiance-sensor` |
| Motor controller / VFD           | `enapter-motor-controller`  |
| PLC / generic controller         | `enapter-plc`               |
| Power meter                      | `enapter-power-meter`       |
| Pump                             | `enapter-pump`              |
| Relay module / switch            | `enapter-light-switch`      |
| Solar panel / PV system          | `enapter-solar-panel`       |
| UCM / DIN-rail module (generic)  | `enapter-module-din-1`      |
| Valve                            | `enapter-valve`             |
| Water filter / purification      | `enapter-water-filter`      |
| Water sensor / leak detector     | `enapter-water-sensor`      |
| Water tank / buffer              | `enapter-water-tank`        |
| Wind turbine                     | `enapter-wind-turbine`      |
