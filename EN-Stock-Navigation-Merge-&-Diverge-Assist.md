<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_CURVE" param="VehicleNaviJunctionAssist" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Stock Navigation Merge & Diverge Assist

**Menu:** Driving \> Stock Navi (vNAVI) \> Curve, Ramp & Junction

---

<!-- CARROT:SETTING:BEGIN VehicleNaviJunctionAssist -->
<a id="VehicleNaviJunctionAssist"></a>

## Stock Navigation Merge & Diverge Assist

`VehicleNaviJunctionAssist`

With external navigation disconnected, caps acceleration at 0.8 m/s² above 36 km/h within 300 m of a stock-navigation merge or diverge. Pressing the accelerator releases the cap. Does not add lane changing or automatic overtaking.

<!-- CARROT:AUTO:BEGIN VehicleNaviJunctionAssist -->
<!-- CARROT:AUTO:SOURCE facts="19965535b2cc2d648371ab5530c40b653882ba64038c98adcba7389c15a67a31" semantic="af8d63142093f468ba2da5049bd36818d6ccbb3f8111c7ec479ab8db3f336aa5" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Stock Navi (vNAVI) \> Curve, Ramp & Junction
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviJunctionAssist -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviJunctionAssist -->
<!-- CARROT:REVIEW reviewed-for="af8d63142093f468ba2da5049bd36818d6ccbb3f8111c7ec479ab8db3f336aa5" reviewed-at="2026-11-27T03:38:19Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

On lowers the acceleration ceiling near a stock-navigation merge or diverge. Off or an accelerator press releases this cap.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Independent of the curve-control switch. External navigation or invalid navigation/road information prevents application.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

This setting does not start or cancel a lane change or automatic overtaking maneuver.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END VehicleNaviJunctionAssist -->

<!-- CARROT:SETTING:END VehicleNaviJunctionAssist -->
