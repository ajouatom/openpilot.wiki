<!-- CARROT:GENERATED schema="1" locale="en" group="DISP_SCREEN" param="ShowPlotMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Show Debug Plot(0)

**Menu:** Display \> On-screen Info

---

<!-- CARROT:SETTING:BEGIN ShowPlotMode -->
<a id="ShowPlotMode"></a>

## Show Debug Plot(0)

`ShowPlotMode`

0: Off 1: Acceleration 2: Speed and acceleration 3: Model 4: Lead acceleration and relative speed 5: Lead acceleration and jerk 6: Steer 7: SteerA 8: Curvature

<!-- CARROT:AUTO:BEGIN ShowPlotMode -->
<!-- CARROT:AUTO:SOURCE facts="e594f847ec6e0cf714e105d3c7ad7273105a272d161dbfa60df03ae182472e9a" semantic="fb6d92c6362d3a1dfe912aca3c319321a0f79769c3e26c2cb9edb2b2b22809f5" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** `0`
- **Range:** `0` ~ `8`
- **Step:** `1`
- **Menu:** Display \> On-screen Info
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ShowPlotMode -->

<!-- CARROT:MANUAL:BEGIN ShowPlotMode -->
<!-- CARROT:REVIEW reviewed-for="fed9a1ccaab19da852200d90359bf75c4ff2d2c99e35ed39b63cfd57c001b853" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The selected value changes behavior as follows.

- `0` — Off
- `1` — Accel
- `2` — Speed+Accel
- `3` — Model
- `4` — Lead
- `5` — Lead2
- `6` — Steer
- `7` — SteerA
- `8` — Curvature
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Check placement and readability on the driving display and enable only the information you need.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END ShowPlotMode -->

<!-- CARROT:SETTING:END ShowPlotMode -->
