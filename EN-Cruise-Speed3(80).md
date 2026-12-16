<!-- CARROT:GENERATED schema="1" locale="en" group="BASIC_SPEEDTABLE" param="CruiseSpeed3" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Cruise Speed3(80)

**Menu:** Driving \> Buttons & Presets \> Speed Presets

---

<!-- CARROT:SETTING:BEGIN CruiseSpeed3 -->
<a id="CruiseSpeed3"></a>

## Cruise Speed3(80)

`CruiseSpeed3`

User 3 speed preset 3.

<!-- CARROT:AUTO:BEGIN CruiseSpeed3 -->
<!-- CARROT:AUTO:SOURCE facts="c74ffa6f03a2096412d14c75d87d7f45f8a73d81ae0ca1b106d781f9e9cddba0" semantic="7751ca3a1144561608ec6c8c7c0dbbbc79d3135838816042714aaf4f767e9989" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `10km/h / mph (IsMetric)`
- **Range:** `1km/h / mph (IsMetric)` ~ `160km/h / mph (IsMetric)`
- **Step:** `10`
- **Display unit:** `km/h / mph (IsMetric)`
- **Menu:** Driving \> Buttons & Presets \> Speed Presets
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CruiseSpeed3 -->

<!-- CARROT:MANUAL:BEGIN CruiseSpeed3 -->
<!-- CARROT:REVIEW reviewed-for="59051302f1a4e45af52a36bacb341eb71ae06202643894d201bc92fa4a66ec35" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Button Mode User 3, Third Speed.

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
<!-- CARROT:MANUAL:END CruiseSpeed3 -->

<!-- CARROT:SETTING:END CruiseSpeed3 -->
