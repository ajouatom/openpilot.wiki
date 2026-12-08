<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_CURVE" param="VehicleNaviCurveSpeedFactor" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Stock Navi Curve Speed Factor (100%)

**Menu:** Driving \> Stock Navi (vNAVI) \> Curve, Ramp & Junction

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveSpeedFactor -->
<a id="VehicleNaviCurveSpeedFactor"></a>

## Stock Navi Curve Speed Factor (100%)

`VehicleNaviCurveSpeedFactor`

Dedicated stock-navigation scale factor applied to the same curvature-speed table (V\_CURVE\_LOOKUP) used by external navigation. Lower values slow down more in curves; higher values pass faster. The curve minimum-speed setting also applies.

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveSpeedFactor -->
<!-- CARROT:AUTO:SOURCE facts="b97965c3c9184cf4aad295620c567124ae8d739ef236696102b0c1b2790e7dd7" semantic="aaad3ab906d8e70da6c5f7a2a7b281dc69775ae082e04462c02597a3b1b0fdd7" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `100%`
- **Range:** `50%` ~ `300%`
- **Step:** `5`
- **Display unit:** `%`
- **Menu:** Driving \> Stock Navi (vNAVI) \> Curve, Ramp & Junction
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCurveSpeedFactor -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCurveSpeedFactor -->
<!-- CARROT:REVIEW reviewed-for="aaad3ab906d8e70da6c5f7a2a7b281dc69775ae082e04462c02597a3b1b0fdd7" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Dedicated stock-navigation scale factor applied to the same curvature-speed table (V_CURVE_LOOKUP) used by external navigation. Lower values slow down more in curves; higher values pass faster. The curve minimum-speed setting also applies.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Check the related parent setting and guidance state. After enabling, verify direction, distance and target speed; disable it if behavior differs from expectations.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Actual CAN reception and driving validation remain separate checks. [Reference](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviCurveSpeedFactor -->

<!-- CARROT:SETTING:END VehicleNaviCurveSpeedFactor -->
