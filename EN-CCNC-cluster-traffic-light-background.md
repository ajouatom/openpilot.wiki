<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_CANFD" param="CcncTrafficBackground" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# CCNC cluster traffic-light background

**Menu:** Vehicle & Hardware \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CcncTrafficBackground -->
<a id="CcncTrafficBackground"></a>

## CCNC cluster traffic-light background

`CcncTrafficBackground`

Match the CCNC background to the traffic light. Red: While detected Green: 2 seconds after the change

<!-- CARROT:AUTO:BEGIN CcncTrafficBackground -->
<!-- CARROT:AUTO:SOURCE facts="e16cc1b332c298179cfbf26d9e65e1235d50a297c49ebdfcef9c8c643d905ca7" semantic="931f6e853bb0f727ff24c2e3621a2674e4cfd7e9fcb0031b09af945c48511fda" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Vehicle & Hardware \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CcncTrafficBackground -->

<!-- CARROT:MANUAL:BEGIN CcncTrafficBackground -->
<!-- CARROT:REVIEW reviewed-for="a384d27d552cb1006f160c4f53c1c2198356bc1f61e0b307e0a7710e03354404" reviewed-at="2026-11-16T08:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Enabling this shows a red cluster background while a red light is detected and green for 2 s after transition to green. Disabling it uses the existing background selection.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

This applies to camera-SCC CAN-FD with openpilot longitudinal control and follows the current Carrot traffic-light state.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CcncTrafficBackground -->

<!-- CARROT:SETTING:END CcncTrafficBackground -->
