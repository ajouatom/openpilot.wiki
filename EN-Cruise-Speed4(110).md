<!-- CARROT:GENERATED schema="1" locale="en" group="BASIC_SPEEDTABLE" param="CruiseSpeed4" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Cruise Speed4(110)

**Menu:** Driving \> Buttons & Presets \> Speed Presets

---

<!-- CARROT:SETTING:BEGIN CruiseSpeed4 -->
<a id="CruiseSpeed4"></a>

## Cruise Speed4(110)

`CruiseSpeed4`

Button Mode User 3, Fourth Speed

<!-- CARROT:AUTO:BEGIN CruiseSpeed4 -->
<!-- CARROT:AUTO:SOURCE facts="756756e57418173f78b8f4fb2764fc2abe599d53945b05359d89cf96f1f4f3a4" semantic="891c17d78cb52e6352b8111f5c3b31dee9faa81724578e0a166784ac6e9dc885" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `10km/h / mph (IsMetric)`
- **Range:** `1km/h / mph (IsMetric)` ~ `160km/h / mph (IsMetric)`
- **Step:** `10`
- **Display unit:** `km/h / mph (IsMetric)`
- **Menu:** Driving \> Buttons & Presets \> Speed Presets
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CruiseSpeed4 -->

<!-- CARROT:MANUAL:BEGIN CruiseSpeed4 -->
<!-- CARROT:REVIEW reviewed-for="ac7086297ada60f91fd3617a42cb2194770993f83985e5f58a244a55983378a3" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Button Mode User 3, Fourth Speed.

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
<!-- CARROT:MANUAL:END CruiseSpeed4 -->

<!-- CARROT:SETTING:END CruiseSpeed4 -->
