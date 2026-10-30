<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_LANECHANGE" param="AutoTurnControlRightLaneChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Automatic right lane change within 250m of a turn

**Menu:** Driving \> Steering \> Lane Change (Auto Turn)

---

<!-- CARROT:SETTING:BEGIN AutoTurnControlRightLaneChange -->
<a id="AutoTurnControlRightLaneChange"></a>

## Automatic right lane change within 250m of a turn

`AutoTurnControlRightLaneChange`

Adds to existing ATC modes 1 and 2. At an eligible lane-change speed and within 250m of a TBT right turn or right fork, requests the right indicator until the turn starts. Requires the Ioniq 5 PE USB2CAN setup, AutoBlinkerControl=2 and LaneChangeNeedTorque=0. Rear admission uses fresh OEM BSD warnings only, without corner distances. Every detected right-lane front target must be at least 5m away now and after a three-second constant-relative-speed projection. Radar errors or stale input block initiation. Steering before a request resets confirmation; driver intervention after a request cancels it.

<!-- CARROT:AUTO:BEGIN AutoTurnControlRightLaneChange -->
<!-- CARROT:AUTO:SOURCE facts="475e51e78f8d8ab94fc428f3972617164766b64bc63e7ecf4c4f92ccd1ebba60" semantic="c48692fb9d93a2cecfd991f2cf1acb911d8c58ea34708f69059fdc357f413f5d" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Steering \> Lane Change (Auto Turn)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoTurnControlRightLaneChange -->

<!-- CARROT:MANUAL:BEGIN AutoTurnControlRightLaneChange -->
<!-- CARROT:REVIEW reviewed-for="c48692fb9d93a2cecfd991f2cf1acb911d8c58ea34708f69059fdc357f413f5d" reviewed-at="2026-10-30T01:54:38.756463+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Off retains existing ATC alone. On adds a right-indicator request to ATC modes 1 and 2 at an eligible lane-change speed and within 250m of a TBT right turn or right fork, until turning starts.

Matching ATC right-lane or right-fork preparation does not block this indicator trigger. All lane/rear/BSD and driver conditions still apply; an already started change is not joined.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Requires the Ioniq 5 PE USB2CAN setup, AutoBlinkerControl=2 and LaneChangeNeedTorque=0. The additional rear gate uses fresh OEM BSD warnings only, without corner distances or the former 20m threshold. Right-front targets must satisfy both current distance >=5m and `distance + relative speed × 3 seconds >=5m`. Checks the full right radar list; stale or faulty radar/BSD input blocks initiation. Existing lane and side-object checks remain.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Actual indicator feedback enters existing lane-change logic. A repeat requires completion, lamps off, a two-second wait and one-second confirmation. Steering before any request restarts confirmation; intervention after a request cancels the current session. No detection is not proof of rear safety; road acceptance remains pending.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END AutoTurnControlRightLaneChange -->

<!-- CARROT:SETTING:END AutoTurnControlRightLaneChange -->
