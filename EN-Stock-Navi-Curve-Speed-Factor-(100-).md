<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CURVE" param="VehicleNaviCurveSpeedFactor" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Stock Navi Curve Speed Factor (100%)

**Menu:** Driving \> Speed & Decel \> Curve & Turn

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveSpeedFactor -->
<a id="VehicleNaviCurveSpeedFactor"></a>

## Stock Navi Curve Speed Factor (100%)

`VehicleNaviCurveSpeedFactor`

Scales the stock-navigation curve target speed. Lower values reduce the target; higher values increase it. The curve minimum-speed setting also applies.

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveSpeedFactor -->
<!-- CARROT:AUTO:SOURCE facts="d7d7c0cb16318975764073a9d7bc6419a2c445c563593453c286d9773bbb4aeb" semantic="f3dffbdf6da55bcf82d808f63277a4b3b715bd7cffaad723d754a4d09841efc5" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `100%`
- **Range:** `50%` ~ `200%`
- **Step:** `5`
- **Display unit:** `%`
- **Menu:** Driving \> Speed & Decel \> Curve & Turn
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCurveSpeedFactor -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCurveSpeedFactor -->
<!-- CARROT:REVIEW reviewed-for="f3dffbdf6da55bcf82d808f63277a4b3b715bd7cffaad723d754a4d09841efc5" reviewed-at="2026-11-27T04:00:00Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Higher values raise the curve target speed; lower values reduce it. The curve minimum-speed setting also applies.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Use to adjust the target while stock-navigation curve control is enabled.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

A higher factor does not override a lower speed candidate or the set-speed limit.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END VehicleNaviCurveSpeedFactor -->

<!-- CARROT:SETTING:END VehicleNaviCurveSpeedFactor -->
