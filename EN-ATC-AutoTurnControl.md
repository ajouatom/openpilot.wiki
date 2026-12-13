<!-- CARROT:GENERATED schema="1" locale="en" group="ATC_GENERAL" param="AutoTurnControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC: AutoTurnControl

**Menu:** ATC · Auto Turn \> General ATC

---

<!-- CARROT:SETTING:BEGIN AutoTurnControl -->
<a id="AutoTurnControl"></a>

## ATC: AutoTurnControl

`AutoTurnControl`

0: off, 1: lane change/turn, 2: lane change/turn + speed, 3: speed. Set the right lane-change distance in details. Zero metres disables it. The add-on operates with mode 1 or 2. When the driver steers against an ATC lane change, the system cancels both the lane change and the automatic indicator request. The vehicle may finish flashing briefly.

<!-- CARROT:AUTO:BEGIN AutoTurnControl -->
<!-- CARROT:AUTO:SOURCE facts="d12ffee51d839ef51ed60a7ec89b619fe493ee082e15e08903c48d63d5635093" semantic="edbda12d6a17563ef0617240bc6fe0c3d5cde841b47c9a808b6a3336b40873cb" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `3`
- **Step:** `1`
- **Menu:** ATC · Auto Turn \> General ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoTurnControl -->

<!-- CARROT:MANUAL:BEGIN AutoTurnControl -->
<!-- CARROT:REVIEW reviewed-for="edbda12d6a17563ef0617240bc6fe0c3d5cde841b47c9a808b6a3336b40873cb" reviewed-at="2026-12-13T10:48:43+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Mode 0 disables ATC, 1 controls lane changes and turns, 2 also controls speed, and 3 controls speed only. The right-turn distance add-on requests a right indicator within its selected distance in modes 1 and 2.

ATC can use Mapbox routes and turn instructions together with Waze speed limits and camera alerts. A connected Carrot navigator takes priority for speed and route guidance, even when its route is empty. If Mapbox instructions become unavailable, their ATC turn guidance is cleared while Waze speed information remains available.

While a right ATC lane change is waiting, white/blue ordinary dashed lines and composite markings whose crossing side is dashed, available space, nearby vehicles and BSD are continuously rechecked. With valid lane-type, vehicle, navigation and radar inputs, conditions held for about 0.2 seconds allow entry without steering torque when `LaneChangeNeedTorque=0`. This includes yellow-dashed to white-dashed transitions and clearance after an obstruction. Each subsequent lane requires the previous boundary crossing and maneuver end to be observed, followed by a fresh condition check. An unconfirmed crossing does not permit another automatic lane change.

The lane-change announcement plays once when an ATC lane change actually starts, including each subsequent lane, instead of at the navigation preparation transition. Navigation countdown waits for the sentence to finish once; vehicle alerts, including urgent warnings, can still interrupt immediately. This announcement does not play for a lane change initiated by the driver's ordinary turn signal, even when navigation points in the same direction.

When the driver steers against an ATC lane change, the system cancels both the lane change and the automatic indicator request. The vehicle may finish flashing briefly.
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
