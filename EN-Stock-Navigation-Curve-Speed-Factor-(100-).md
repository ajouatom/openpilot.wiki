<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CURVE" param="VehicleNaviCurveSpeedFactor" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Stock Navigation Curve Speed Factor (100%)

**Menu:** Driving \> Speed & Decel \> Curve & Turn

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveSpeedFactor -->
<a id="VehicleNaviCurveSpeedFactor"></a>

## Stock Navigation Curve Speed Factor (100%)

`VehicleNaviCurveSpeedFactor`

Scales the curve speed calculated from the 0x4BA curvature profile. 100% uses the calculated value; lower values slow down more and higher values slow down less. Changes take effect within about one second while driving.

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveSpeedFactor -->
<!-- CARROT:AUTO:SOURCE facts="779033ffff33b5383ac3d400948ef82b71e8ce8a8cce81973b921f259ab23c65" semantic="1d92f8de4c0bd777d671c6ec263131fca5797218a25d0b56be80028e4ad16860" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `100%`
- **Range:** `50%` ~ `200%`
- **Step:** `10`
- **Display unit:** `%`
- **Menu:** Driving \> Speed & Decel \> Curve & Turn
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCurveSpeedFactor -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCurveSpeedFactor -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviCurveSpeedFactor -->

<!-- CARROT:SETTING:END VehicleNaviCurveSpeedFactor -->
