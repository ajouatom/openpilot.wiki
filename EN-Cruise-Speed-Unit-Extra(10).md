<!-- CARROT:GENERATED schema="1" locale="en" group="BUTTON_UNIT" param="CruiseSpeedUnit" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Cruise Speed Unit Extra(10)

**Menu:** Driving \> Buttons & Presets \> Speed Units

---

<!-- CARROT:SETTING:BEGIN CruiseSpeedUnit -->
<a id="CruiseSpeedUnit"></a>

## Cruise Speed Unit Extra(10)

`CruiseSpeedUnit`

SET/DECEL up/down speed unit(mode1,2,3, GasTok)

<!-- CARROT:AUTO:BEGIN CruiseSpeedUnit -->
<!-- CARROT:AUTO:SOURCE facts="502d95ca34bb724a4f5db00810ec732cdc8d280f6d74bf8155a65ce2e1fad225" semantic="8da0c6b85bebcba9dae1c8bf3dd0e9aef9d3d9a2bc865b3414fd3ac3a6eb0453" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `10km/h / mph (IsMetric)`
- **Range:** `1km/h / mph (IsMetric)` ~ `100km/h / mph (IsMetric)`
- **Step:** `1`
- **Display unit:** `km/h / mph (IsMetric)`
- **Menu:** Driving \> Buttons & Presets \> Speed Units
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CruiseSpeedUnit -->

<!-- CARROT:MANUAL:BEGIN CruiseSpeedUnit -->
<!-- CARROT:REVIEW reviewed-for="a5e07bb426bb832d07d78bd6f304a09aae259509b726f72c8de9fb610763a878" reviewed-at="2026-09-22T02:17:36+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

SET/DECEL up/down speed unit(mode1,2,3, GasTok).

- **Higher:** Increases each set-speed step in user button modes and accelerator-tap operation.
- **Lower:** Reduces each adjustment step.

On Volkswagen, this unit applies to separate +/- speed adjustments, not to SET selecting current speed or RES restoring the previous speed. The 10 km/h step for long presses and stage-two swipes is unchanged by this setting.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Verify the set-speed change amount and timing for both a single press and a long press.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/buttons-presets.md)

This setting is interpreted in km/h or mph according to the device metric preference. Web display and entry use that same unit; existing saved values and profile numbers are not migrated.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CruiseSpeedUnit -->

<!-- CARROT:SETTING:END CruiseSpeedUnit -->
