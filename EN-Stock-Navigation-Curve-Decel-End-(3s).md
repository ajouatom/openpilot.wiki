<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CURVE" param="VehicleNaviCurveCtrlEnd" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Stock Navigation Curve Decel End (3s)

**Menu:** Driving \> Speed & Decel \> Curve & Turn

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveCtrlEnd -->
<a id="VehicleNaviCurveCtrlEnd"></a>

## Stock Navigation Curve Decel End (3s)

`VehicleNaviCurveCtrlEnd`

Sets how many seconds before the 0x4BA curvature spot the target speed is reached. Lower values delay deceleration. Changes take effect while driving.

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveCtrlEnd -->
<!-- CARROT:AUTO:SOURCE facts="c3d3df253ad35a0e44abef6a289bd4263cea496c6a37f5de7331372ef96482f1" semantic="4650a07ce3804bdf76b4ed69bafc351a812a9a1e2e1a64f1db4aa3b22e54b9db" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `3s`
- **Range:** `0s` ~ `10s`
- **Step:** `1`
- **Display unit:** `s`
- **Menu:** Driving \> Speed & Decel \> Curve & Turn
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCurveCtrlEnd -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCurveCtrlEnd -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviCurveCtrlEnd -->

<!-- CARROT:SETTING:END VehicleNaviCurveCtrlEnd -->
