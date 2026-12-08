<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_CURVE" param="VehicleNaviCurveMppControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Allow Curve Control on Most Probable Path (MPP)

**Menu:** Driving \> Stock Navi (vNAVI) \> Curve, Ramp & Junction

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveMppControl -->
<a id="VehicleNaviCurveMppControl"></a>

## Allow Curve Control on Most Probable Path (MPP)

`VehicleNaviCurveMppControl`

With stock-navigation curve control enabled, also allows the predicted path without a destination. Turn off to use destination guidance only. Highway/ramp and path-validity conditions still apply.

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveMppControl -->
<!-- CARROT:AUTO:SOURCE facts="b6ddddf81447bf31fcbed3d201650bbccea314b69586e2367ff3299c4bf81b87" semantic="f2bc892c64eb962d067a221b6525848640d49c1862ae2671480f736fcd7770e8" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `1`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Stock Navi (vNAVI) \> Curve, Ramp & Junction
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCurveMppControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCurveMppControl -->
<!-- CARROT:REVIEW reviewed-for="f2bc892c64eb962d067a221b6525848640d49c1862ae2671480f736fcd7770e8" reviewed-at="2026-11-27T03:38:19Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

On also permits the predicted path without a destination. Off uses curves on destination-guidance paths only.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Enable stock-navigation curve control first. An unknown path never authorizes deceleration.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

A predicted path does not establish exit intent. Ramp control still requires its separate direction checks.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END VehicleNaviCurveMppControl -->

<!-- CARROT:SETTING:END VehicleNaviCurveMppControl -->
