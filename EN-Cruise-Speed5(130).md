<!-- CARROT:GENERATED schema="1" locale="en" group="BASIC_SPEEDTABLE" param="CruiseSpeed5" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Cruise Speed5(130)

**Menu:** Driving \> Buttons & Presets \> Speed Presets

---

<!-- CARROT:SETTING:BEGIN CruiseSpeed5 -->
<a id="CruiseSpeed5"></a>

## Cruise Speed5(130)

`CruiseSpeed5`

User 3 speed preset 5.

<!-- CARROT:AUTO:BEGIN CruiseSpeed5 -->
<!-- CARROT:AUTO:SOURCE facts="2c12e69832f4c3b796ef290a6c052465da2b2bb1ff1d4b7578ff2e7a5712a96f" semantic="82470fd0e0856dd3a52d5f4019e4bc0afc5b674be916e31f92846ef832ee7cd2" review="needs_review" -->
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
