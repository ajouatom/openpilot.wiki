<!-- CARROT:GENERATED schema="1" locale="en" group="BUTTON_UNIT" param="CruiseSpeedUnit" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Cruise Speed Unit Extra(10)

**Menu:** Driving \> Buttons & Presets \> Speed Units

---

<!-- CARROT:SETTING:BEGIN CruiseSpeedUnit -->
<a id="CruiseSpeedUnit"></a>

## Cruise Speed Unit Extra(10)

`CruiseSpeedUnit`

Speed step for user modes and accelerator taps.

<!-- CARROT:AUTO:BEGIN CruiseSpeedUnit -->
<!-- CARROT:AUTO:SOURCE facts="ae67878d8f10c5aedb5baf34fc395bca96f316214a4fde1c945964d7f2595929" semantic="5de30c48e69be4a4eb197fa6ddd91fb9486bf850b2f77d868d0f848877883f36" review="needs_review" -->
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
