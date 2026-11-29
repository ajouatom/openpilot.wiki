<!-- CARROT:GENERATED schema="1" locale="en" group="BASIC_SPEEDTABLE" param="CruiseSpeed5" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Cruise Speed5(130)

**Menu:** Driving \> Buttons & Presets \> Speed Presets

---

<!-- CARROT:SETTING:BEGIN CruiseSpeed5 -->
<a id="CruiseSpeed5"></a>

## Cruise Speed5(130)

`CruiseSpeed5`

Button Mode User 3, Fifth Speed

<!-- CARROT:AUTO:BEGIN CruiseSpeed5 -->
<!-- CARROT:AUTO:SOURCE facts="a7e4a2828845c7c589bd4c4829105d723b44de0d104757b0ab7ff6e01bf6b384" semantic="ecfe90e444278c59f6a0702c6c631c832eb8ebbd13b713854c08678d95f34c97" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `10km/h / mph (IsMetric)`
- **Range:** `1km/h / mph (IsMetric)` ~ `160km/h / mph (IsMetric)`
- **Step:** `10`
- **Display unit:** `km/h / mph (IsMetric)`
- **Menu:** Driving \> Buttons & Presets \> Speed Presets
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CruiseSpeed5 -->

<!-- CARROT:MANUAL:BEGIN CruiseSpeed5 -->
<!-- CARROT:REVIEW reviewed-for="4f5399da811d8c57562e2c8901d3e1981b91ac7eb5fc00f5166aedd4855f3b28" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Button Mode User 3, Fifth Speed.

- **Higher:** Raises the set speed for this step.
- **Lower:** Lowers the set speed for this step.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Set the button mode to User 3, then verify the step order and set speed at each step.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/buttons-presets.md)

This setting is interpreted in km/h or mph according to the device metric preference. Web display and entry use that same unit; existing saved values and profile numbers are not migrated.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CruiseSpeed5 -->

<!-- CARROT:SETTING:END CruiseSpeed5 -->
