<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_LANECHANGE" param="ShareData" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ONNX Lane and BSD Detection

**Menu:** Driving \> Steering \> Lane Change (Auto Turn)

---

<!-- CARROT:SETTING:BEGIN ShareData -->
<a id="ShareData"></a>

## ONNX Lane and BSD Detection

`ShareData`

Enable on-device solid/dashed lane and camera blindspot detection. BSD checks only the requested lane-change side at 30–120 km/h with a target lane at least 3 m wide. Turning this off stops the vision service and preserves vehicle BSD. mici shows lane types, processing time, and BSD status.

<!-- CARROT:AUTO:BEGIN ShareData -->
<!-- CARROT:AUTO:SOURCE facts="bb55821b81647ad3228ae9d07a577fccd16efce25900c2d9ccdf488ace31932f" semantic="a67663a83cbf6b512d805363503b54993ba9ef957d82be9a436632fd3871df50" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Steering \> Lane Change (Auto Turn)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ShareData -->

<!-- CARROT:MANUAL:BEGIN ShareData -->
<!-- CARROT:REVIEW reviewed-for="a67663a83cbf6b512d805363503b54993ba9ef957d82be9a436632fd3871df50" reviewed-at="2026-09-06T10:17:21+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

When enabled, the comma device classifies camera lane markings and checks blind spots. Disabling it stops the vision service while preserving vehicle BSD.

- Lane classification runs continuously while camera frames are available.
- Camera BSD checks only the requested lane-change side at 30–120 km/h with a target lane at least 3 m wide.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Use this switch in Carrot Web. Existing saved values are preserved; the setting and mici display update within a few seconds.

The mici VISION card shows left/right lane types, the latest processing time, and BSD status. Hiding the camera view still leaves the card and BSD warnings visible.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

The update includes OpenCV, installed into a local writable directory during normal device startup. No separate pip installation is needed.

BSD standby means that side is not currently being evaluated. No detection does not guarantee the entire blind spot is clear; after disabling the service, its last results disappear when they expire.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END ShareData -->

<!-- CARROT:SETTING:END ShareData -->
