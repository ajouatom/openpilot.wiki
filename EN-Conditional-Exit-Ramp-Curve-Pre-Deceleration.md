<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_CURVE" param="VehicleNaviRampCurveControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Conditional Exit Ramp Curve Pre-Deceleration

**Menu:** Driving \> Stock Navi (vNAVI) \> Curve, Ramp & Junction

---

<!-- CARROT:SETTING:BEGIN VehicleNaviRampCurveControl -->
<a id="VehicleNaviRampCurveControl"></a>

## Conditional Exit Ramp Curve Pre-Deceleration

`VehicleNaviRampCurveControl`

Slow for an exit ramp when the nearby exit and active turn signal match. Excludes hazard lights.

<!-- CARROT:AUTO:BEGIN VehicleNaviRampCurveControl -->
<!-- CARROT:AUTO:SOURCE facts="9dbe6a7c519f277c2ed9358f3c5179c0d96278a8de02ba2d28e8ce4e7d4d043b" semantic="97274fdee125f02cf4b4356aa9c231887c9ac326ca92996446ed86baa6082ad3" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `1`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Stock Navi (vNAVI) \> Curve, Ramp & Junction
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviRampCurveControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviRampCurveControl -->
<!-- CARROT:REVIEW reviewed-for="ee2a52acd5305f6b3c38ac12c5f133dd2085dc76feb7bc0a29224bb86753cf1a" reviewed-at="2026-11-27T03:38:19Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

On uses a supported ramp curve when a nearby exit direction matches a single turn signal. Off excludes ramp-branch curves.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Requires stock-navigation curve control. Unknown exit direction and hazard lights prevent application.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Unrelated branch paths are excluded. A turn signal alone cannot supply missing ramp information.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END VehicleNaviRampCurveControl -->

<!-- CARROT:SETTING:END VehicleNaviRampCurveControl -->
