<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_CURVE" param="VehicleNaviCurveCtrlEnd" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Stock Navi Curve Decel Lead Time (3 s)

**Menu:** Driving \> Stock Navi (vNAVI) \> Curve, Ramp & Junction

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveCtrlEnd -->
<a id="VehicleNaviCurveCtrlEnd"></a>

## Stock Navi Curve Decel Lead Time (3 s)

`VehicleNaviCurveCtrlEnd`

Lead time for reaching the target speed before the curve point. Higher values finish deceleration earlier. Independent of the camera deceleration lead time.

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveCtrlEnd -->
<!-- CARROT:AUTO:SOURCE facts="3dc49c6b0f6f60077918bb74b6ed14cb21c004e9915f72a38f7c4e82d59f5bbe" semantic="7c5f3d2cce67d600548d092cac14e0ee32567c9cb7f9947adbe038aad336a3c8" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `3`
- **Range:** `0` ~ `10`
- **Step:** `1`
- **Menu:** Driving \> Stock Navi (vNAVI) \> Curve, Ramp & Junction
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCurveCtrlEnd -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCurveCtrlEnd -->
<!-- CARROT:REVIEW reviewed-for="7c5f3d2cce67d600548d092cac14e0ee32567c9cb7f9947adbe038aad336a3c8" reviewed-at="2026-11-27T03:38:19Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Higher values plan to reach the target earlier before the curve. Lower values finish closer to it; zero adds no time margin.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Use to adjust when curve deceleration finishes. Current speed and the navigation deceleration rate also affect braking.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Independent of the speed-camera deceleration completion time.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END VehicleNaviCurveCtrlEnd -->

<!-- CARROT:SETTING:END VehicleNaviCurveCtrlEnd -->
