<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_LANECHANGE" param="AutoTurnControlRightLaneChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Automatic right lane change within 250m of a turn

**Menu:** Driving \> Steering \> Lane Change (Auto Turn)

---

<!-- CARROT:SETTING:BEGIN AutoTurnControlRightLaneChange -->
<a id="AutoTurnControlRightLaneChange"></a>

## Automatic right lane change within 250m of a turn

`AutoTurnControlRightLaneChange`

Adds to existing ATC modes 1 and 2. At 10km/h or above and within 250m of a TBT right turn or right fork, requests the right indicator until the turn starts. Requires the Ioniq 5 PE USB2CAN setup, AutoBlinkerControl=2 and LaneChangeNeedTorque=0. Rear admission uses fresh OEM BSD warnings only, without corner distances. Every detected right-lane front target must be at least 5m away now and after a three-second constant-relative-speed projection. Radar errors or stale input block initiation. Steering before a request resets confirmation; driver intervention after a request cancels it. Signals started below 30km/h remain indication-only until they end; only starts at or above 30km/h enter ordinary lane-change handling. Requires at least 2.5m beyond the right boundary to the road edge.

<!-- CARROT:AUTO:BEGIN AutoTurnControlRightLaneChange -->
<!-- CARROT:AUTO:SOURCE facts="5f64caf0142e6a1741f77ba49fe11e4838aed92578097ebdabf7552d89331de8" semantic="b11cc7a47c78cbe585ebcaa35680ff4be0bf61d063daa920a4c10522733b89e2" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Steering \> Lane Change (Auto Turn)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoTurnControlRightLaneChange -->

<!-- CARROT:MANUAL:BEGIN AutoTurnControlRightLaneChange -->
<!-- CARROT:REVIEW reviewed-for="b11cc7a47c78cbe585ebcaa35680ff4be0bf61d063daa920a4c10522733b89e2" reviewed-at="2026-11-01T02:30:35.279765+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Within 250m of a right TBT, checks the right lane/edge clearance, valid BSD and current/projected three-second front gaps. Existing ATC preparation, audio and execution conditions remain.

Signals started below 30km/h remain indication-only until they end. Starts at or above 30km/h enter ordinary lane-change handling, whose admission still determines execution.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END AutoTurnControlRightLaneChange -->

<!-- CARROT:SETTING:END AutoTurnControlRightLaneChange -->
