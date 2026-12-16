<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_CURVE" param="VehicleNaviCurveControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Stock Navigation Curve Deceleration

**Menu:** Driving \> Stock Navi (vNAVI) \> Curve, Ramp & Junction

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveControl -->
<a id="VehicleNaviCurveControl"></a>

## Stock Navigation Curve Deceleration

`VehicleNaviCurveControl`

Slow before highway and ramp curves using stock navigation when external navigation is disconnected. Supported Hyundai/Kia/Genesis vehicles only.

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveControl -->
<!-- CARROT:AUTO:SOURCE facts="4f14c659ef4f0524ca96e5108491a1e7c6388cf8389944497ba163cfba861c50" semantic="9e898a0cbd78284c9d1439772dc400614df2e2e6eee9c9525897d51a4a4e4bed" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Stock Navi (vNAVI) \> Curve, Ramp & Junction
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCurveControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCurveControl -->
<!-- CARROT:REVIEW reviewed-for="c120f6ec7550e093165934396e842d1e260e220a7df544ae5de477660ed6c1cd" reviewed-at="2026-11-27T03:38:19Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

On uses valid stock-navigation curves as a deceleration candidate. Off releases curve control; the reference-speed display may remain.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Use with a supported stock-navigation data stream. External navigation, an expired path or lost road information prevents application.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

The calculated speed is not a guaranteed safe road speed. Other lower speed candidates still take priority.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END VehicleNaviCurveControl -->

<!-- CARROT:SETTING:END VehicleNaviCurveControl -->
