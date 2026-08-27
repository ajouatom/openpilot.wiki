<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CURVE" param="VehicleNaviCurveMppControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Curve Deceleration Without a Destination

**Menu:** Driving \> Speed & Decel \> Curve & Turn

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveMppControl -->
<a id="VehicleNaviCurveMppControl"></a>

## Curve Deceleration Without a Destination

`VehicleNaviCurveMppControl`

Also use curvature from the most probable path (MPP) when no destination route is active. At intersections or branches, the predicted path may differ from the actual path and cause unnecessary deceleration. Changes apply while driving.

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveMppControl -->
<!-- CARROT:AUTO:SOURCE facts="eaae25f98cb866ad31f8716e98faf54a24f70a2044ec9745e7ee71220b7ec3c2" semantic="c12982224ff5c350510c6ef0a84c3570e0ca8ffecb21fe3c54a0b894579e87dd" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Speed & Decel \> Curve & Turn
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCurveMppControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCurveMppControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviCurveMppControl -->

<!-- CARROT:SETTING:END VehicleNaviCurveMppControl -->
