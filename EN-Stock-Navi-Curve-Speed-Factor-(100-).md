<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_CURVE" param="VehicleNaviCurveSpeedFactor" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Stock Navi Curve Speed Factor (100%)

**Menu:** Driving \> Stock Navi (vNAVI) \> Curve, Ramp & Junction

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveSpeedFactor -->
<a id="VehicleNaviCurveSpeedFactor"></a>

## Stock Navi Curve Speed Factor (100%)

`VehicleNaviCurveSpeedFactor`

Lower values reduce the stock navigation curve target. The minimum curve speed still applies.

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveSpeedFactor -->
<!-- CARROT:AUTO:SOURCE facts="274b6655f7f81f92a7b528618f8498bc26d23072581e3c9dac900cdf4a09db83" semantic="a28b989e6b3d8e5787a6344e8831da97f310af5be21f61ffaff9c10c9ff990a2" review="needs_review" -->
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
