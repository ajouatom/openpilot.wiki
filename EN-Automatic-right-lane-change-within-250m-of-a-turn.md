<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_LANECHANGE" param="AutoTurnControlRightLaneChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Automatic right lane change within 250m of a turn

**Menu:** Driving \> Steering \> Lane Change (Auto Turn)

---

<!-- CARROT:SETTING:BEGIN AutoTurnControlRightLaneChange -->
<a id="AutoTurnControlRightLaneChange"></a>

## Automatic right lane change within 250m of a turn

`AutoTurnControlRightLaneChange`

Adds to existing ATC modes 1 and 2. At an eligible lane-change speed and within 250m of a TBT right turn or right fork, requests the right indicator until the turn starts. Requires the Ioniq 5 PE USB2CAN setup, AutoBlinkerControl=2 and LaneChangeNeedTorque=0. Checks fresh BSD/corner inputs, a right lane and a valid rear gap of at least 20m for a detected vehicle. Steering before a request resets confirmation; driver intervention after a request cancels it.

<!-- CARROT:AUTO:BEGIN AutoTurnControlRightLaneChange -->
<!-- CARROT:AUTO:SOURCE facts="2f6b396672ba5c4d54901884e3d25bae3ff205fd929e04262826d29df828c5b5" semantic="5ee9c83f27af361078663b80a7a24e519c3a19f7b4c9011562b1408f63e057b7" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Steering \> Lane Change (Auto Turn)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoTurnControlRightLaneChange -->

<!-- CARROT:MANUAL:BEGIN AutoTurnControlRightLaneChange -->
<!-- CARROT:REVIEW reviewed-for="5ee9c83f27af361078663b80a7a24e519c3a19f7b4c9011562b1408f63e057b7" reviewed-at="2026-10-30T11:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Off retains existing ATC alone. On adds a right-indicator request to ATC modes 1 and 2 at an eligible lane-change speed and within 250m of a TBT right turn or right fork, until turning starts.

Matching ATC right-lane or right-fork preparation does not block this indicator trigger. All lane/rear/BSD and driver conditions still apply; an already started change is not joined.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Requires the Ioniq 5 PE USB2CAN setup, AutoBlinkerControl=2 and LaneChangeNeedTorque=0. Checks the right lane and fresh BSD/corner inputs; a detected rear vehicle needs a valid gap of at least 20m. Saturated, special and stale values block the trigger.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Actual indicator feedback enters existing lane-change logic. A repeat requires completion, lamps off, a two-second wait and one-second confirmation. Steering before any request restarts confirmation; intervention after a request cancels the current session. No detection is not proof of rear safety; road acceptance remains pending.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END AutoTurnControlRightLaneChange -->

<!-- CARROT:SETTING:END AutoTurnControlRightLaneChange -->
