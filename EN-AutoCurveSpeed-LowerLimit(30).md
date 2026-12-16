<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CURVE" param="AutoCurveSpeedLowerLimit" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# AutoCurveSpeed LowerLimit(30)

**Menu:** Driving \> Speed & Decel \> Curve & Turn

---

<!-- CARROT:SETTING:BEGIN AutoCurveSpeedLowerLimit -->
<a id="AutoCurveSpeedLowerLimit"></a>

## AutoCurveSpeed LowerLimit(30)

`AutoCurveSpeedLowerLimit`

Minimum target speed for curves.

<!-- CARROT:AUTO:BEGIN AutoCurveSpeedLowerLimit -->
<!-- CARROT:AUTO:SOURCE facts="e9e888d9a6bf39bebb1827a6d15915fd3f4e343d075fb02bd70b1531cc1f51c6" semantic="b2760b0881d69e31b5beb2f6b368d737a3f2542472f662e10dc5afad78f8de18" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `30km/h`
- **Range:** `10km/h` ~ `200km/h`
- **Step:** `10`
- **Display unit:** `km/h`
- **Menu:** Driving \> Speed & Decel \> Curve & Turn
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoCurveSpeedLowerLimit -->

<!-- CARROT:MANUAL:BEGIN AutoCurveSpeedLowerLimit -->
<!-- CARROT:REVIEW reviewed-for="185888d940778f15492f4238006adf9ccc06f2ab8e488209936b2cf8bd099102" reviewed-at="2026-09-11T13:36:03+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Sets the target-speed floor for vision curves and route turns. Vision control applies this floor to the curve target before using remaining distance to calculate the current approach ceiling.

- **Higher:** Prevents even sharp curves from selecting a target below the higher floor.
- **Lower:** Allows a lower curve target speed.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Adjust this separately from the curve factor when a target-speed floor is needed.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

This value does not guarantee a safe speed for the road. A high floor can prevent necessary slowing.

With metric mode off, web display, numeric entry and +/− use mph. Entries are rounded to existing storage precision and redisplayed. Description examples retain their explicitly stated units. Existing saved values and profiles are not migrated.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoCurveSpeedLowerLimit -->

<!-- CARROT:SETTING:END AutoCurveSpeedLowerLimit -->
