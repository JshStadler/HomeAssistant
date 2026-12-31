# ESPHome devices

Use the Builder filename when copying a configuration into ESPHome. Some older files in this repository have no extension. All 12 configurations passed `esphome config` with ESPHome 2026.12.3 and test credentials.

| Device | Repository file | Builder filename |
| --- | --- | --- |
| 24V Axpert and SmartShunt | [24V inverter](Axpert-24V-Inverter-with-Float-Charge-Fix-%26-Victron-Shunt.yaml) | `24v-axpert-inverter-and-shunt.yaml` |
| 48V Kodak and SmartShunt | [48V inverter](Axpert-48V-Inverter-with-Float-Charge-Fix-%26-Victron-Shunt.yaml) | `kodak-inverter--shunt-48v.yaml` |
| Centurion D5 Evo | [Centurion-D5-Evo_Bell_BLE](Centurion-D5-Evo_Bell_BLE) | `centurion-d5-evo-ble.yaml` |
| CO₂ sensor | [CO2-Sensor](CO2-Sensor) | `co2-sensor.yaml` |
| Cupboard LED strip | [Cupboard-LED-Sensors](Cupboard-LED-Sensors) | `mmwave-test.yaml` |
| Window LED strip | [Window-LED](Window-LED) | `led-strip-test.yaml` |
| East geyser | [East](geyser-controller-east.yaml) | `geyser-controller-east.yaml` |
| West geyser | [West](geyser-controller-west.yaml) | `geyser-controller-west.yaml` |
| AC smart plug | [AC](ac-smart-plug.yaml) | `ac-smart-plug.yaml` |
| Monitor smart plug | [Monitor-Smartplug](Monitor-Smartplug) | `monitor-smartplug.yaml` |
| Monitor Lights smart plug | [Monitor Lights](smartpad-em32-smart-plug-196ed4.yaml) | `smartpad-em32-smart-plug-196ed4.yaml` |
| Spare smart plug | [Spare](spare-smart-plug.yaml) | `spare-smart-plug.yaml` |

For the gate controller, copy the six `.h` files in this directory alongside its YAML and keep [components/gate_ble_signal](components/gate_ble_signal) in the same relative location.

## Private settings

Keep `secrets.yaml` beside the device files and out of Git. Supply the `!secret` values used by each configuration. Review the static IP settings before installing on a different network.

Five values that are inline on the original devices use private references here.

| Device | Additional entry in `secrets.yaml` | Value |
| --- | --- | --- |
| Monitor Lights | `monitor_lights_api_key` | Existing ESPHome API encryption key for this plug |
| Spare | `spare_smart_plug_api_key` | Existing ESPHome API encryption key for this plug |
| 24V Axpert | `axpert24_ble_mac` | MAC address of the 24V SmartShunt |
| 48V Kodak | `kodak_ble_mac` | MAC address of the 48V SmartShunt |
| Centurion | `car_ble_address` | Vehicle Bluetooth address, or an empty quoted string to disable vehicle scanning |

Quote each MAC address and use colon-separated pairs. The 24V Instant Readout key uses the existing spelling `axper24_shunt_ble_instant_readout_key`. The Kodak uses `kodak_instant_readout_key`.
