<!-- CARROT:GENERATED schema="1" locale="en" group="ATC_GENERAL" param="AutoTurnControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC: AutoTurnControl

**Menu:** ATC · Auto Turn \> General ATC

---

<!-- CARROT:SETTING:BEGIN AutoTurnControl -->
<a id="AutoTurnControl"></a>

## ATC: AutoTurnControl

`AutoTurnControl`

0: Off 1: Lane changes and turns 2: Lane changes, turns and speed control 3: Speed control only

<!-- CARROT:AUTO:BEGIN AutoTurnControl -->
<!-- CARROT:AUTO:SOURCE facts="6195793949b2816d9575ca54afa233458cf003777cd766260121250cdc284045" semantic="efa6027fb90bc05e57e67185ddf79ecacbeedbe08cc10a129176f3ed8e3f31b0" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `3`
- **Step:** `1`
- **Menu:** ATC · Auto Turn \> General ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoTurnControl -->

<!-- CARROT:MANUAL:BEGIN AutoTurnControl -->
<!-- CARROT:REVIEW reviewed-for="efa6027fb90bc05e57e67185ddf79ecacbeedbe08cc10a129176f3ed8e3f31b0" reviewed-at="2026-12-21T15:30:46+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Mode 0 disables ATC, 1 controls lane changes and turns, 2 also controls speed, and 3 controls speed only. The right-turn distance add-on requests a right indicator within its selected distance in modes 1 and 2.

ATC can use Mapbox routes and turn instructions together with Waze speed limits and camera alerts. A connected Carrot navigator takes priority for speed and route guidance, even when its route is empty. If Mapbox instructions become unavailable, their ATC turn guidance is cleared while Waze speed information remains available.

While a right ATC lane change is waiting, white/blue ordinary dashed lines and composite markings whose crossing side is dashed, available space, nearby vehicles and BSD are continuously rechecked. With valid lane-type, vehicle, navigation and radar inputs, conditions held for about 0.2 seconds allow entry without steering torque when `LaneChangeNeedTorque=0`. This includes yellow-dashed to white-dashed transitions and clearance after an obstruction. Each subsequent lane requires the previous boundary crossing and maneuver end to be observed, followed by a fresh condition check. An unconfirmed crossing does not permit another automatic lane change.

The lane-change announcement plays once when an ATC lane change actually starts, including each subsequent lane, instead of at the navigation preparation transition. Navigation countdown waits for the sentence to finish once; vehicle alerts, including urgent warnings, can still interrupt immediately. This announcement does not play for a lane change initiated by the driver's ordinary turn signal, even when navigation points in the same direction.

When the driver steers against an ATC lane change, the system cancels both the lane change and the automatic indicator request. The vehicle may finish flashing briefly.

When an explicit left or right turn is within 40 m, a pending automatic lane change waits for the turn conditions. Lane changes already underway and driver lever requests keep their existing behavior. Fork guidance is unaffected.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Select the right lane-change distance in ATC details. Higher values check conditions earlier, while lower values wait until closer to the turn.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

On restart, retired mode 4 migrates to mode 1. The distance becomes 250m when no separate value exists, and an explicit value is preserved.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END AutoTurnControl -->

<!-- CARROT:SETTING:END AutoTurnControl -->
