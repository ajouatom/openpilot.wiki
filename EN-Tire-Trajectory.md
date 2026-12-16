<!-- CARROT:GENERATED schema="1" locale="en" group="DISP_PATH" param="CarrotTireTrajectory" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Tire Trajectory

**Menu:** Display \> Path Display

---

<!-- CARROT:SETTING:BEGIN CarrotTireTrajectory -->
<a id="CarrotTireTrajectory"></a>

## Tire Trajectory

`CarrotTireTrajectory`

Show lane departure on tire tracks in green to red. Show lateral offset in meters below.

<!-- CARROT:AUTO:BEGIN CarrotTireTrajectory -->
<!-- CARROT:AUTO:SOURCE facts="9d6e300439f4ef04cac5e605d567b2ce6ddca8eac012be2194282b8b625324de" semantic="be456312d8763011d17bdf6a392505fb2a2327ccfbc4c93e0bb65a1b7d751d05" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Display \> Path Display
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotTireTrajectory -->

<!-- CARROT:MANUAL:BEGIN CarrotTireTrajectory -->
<!-- CARROT:REVIEW reviewed-for="5a96ee68d440c85103f4c4ff1d0ac55cc74ac347d5e3536e424bbf25810c2a34" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The selected value changes behavior as follows.

- `0` — Off
- `1` — On
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Switch cruise and lane-mode states on the driving display and verify that path shape and color change as intended.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CarrotTireTrajectory -->

<!-- CARROT:SETTING:END CarrotTireTrajectory -->
