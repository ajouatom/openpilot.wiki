<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CURVE" param="VehicleNaviCurveControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Stock Navigation Curve Deceleration

**Menu:** Driving \> Speed & Decel \> Curve & Turn

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveControl -->
<a id="VehicleNaviCurveControl"></a>

## Stock Navigation Curve Deceleration

`VehicleNaviCurveControl`

Use the stock-navigation CAN 0x4BA forward-curvature profile for automatic curve deceleration. Control is applied only when 0x4B9 confirms a calculated destination route, preventing deceleration for an incorrectly predicted branch. This is experimental and should only be enabled on a validated vehicle.

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveControl -->
<!-- CARROT:AUTO:SOURCE facts="1adfaeaa78526dd45fd50f579339c4309d6e2a58f6f052e796811f20b50dd125" semantic="544b6b0c1b44279e7382c7467e16554556b357f329178de606b48aad1178fd7e" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Speed & Decel \> Curve & Turn
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCurveControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCurveControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviCurveControl -->

<!-- CARROT:SETTING:END VehicleNaviCurveControl -->
