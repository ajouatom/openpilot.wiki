<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_LANECHANGE" param="AutoTurnControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC: AutoTurnControl

**Menu:** Driving \> Steering \> Lane Change (Auto Turn)

---

<!-- CARROT:SETTING:BEGIN AutoTurnControl -->
<a id="AutoTurnControl"></a>

## ATC: AutoTurnControl

`AutoTurnControl`

0: off, 1: lane change/turn, 2: lane change/turn + speed, 3: speed. Enable the separate 250m right lane-change add-on in details; it operates only with mode 1 or 2.

<!-- CARROT:AUTO:BEGIN AutoTurnControl -->
<!-- CARROT:AUTO:SOURCE facts="17f068dbd2124bf05d124a269654645dbad0496bba59917db00852103e370ee0" semantic="58458e90d4761aa634870cc02797cd8fb5a9471568f5abcc919b09f281813461" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `3`
- **Step:** `1`
- **Menu:** Driving \> Steering \> Lane Change (Auto Turn)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoTurnControl -->

<!-- CARROT:MANUAL:BEGIN AutoTurnControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

- `0`: Off.
- `1`: Existing ATC lane changes.
- `2`: Existing ATC lane changes and speed control.
- `3`: ATC speed control only.
- `4`: At an eligible lane-change speed and within 250 m of a TBT right turn, trigger only the physical right indicator before turning starts. The existing lane-change controller receives actual lamp feedback. This does not enable mode 2 speed control.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Mode 4 requires the supported Ioniq 5 PE/Jetson USB2CAN profile, automatic indicators mode 2, and lane changes without torque confirmation. It checks the right lane, BSD and fresh rear distance; gaps below 20 m, saturated and invalid observations block the trigger. Completion and lamps off require a new check before another trigger; driver steering cancels.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

The distance is a fixed 250 m, not speed plus distance. No detection does not prove free rear space, and road safety has not been validated. Existing manual and remote lane-change conditions are unchanged.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END AutoTurnControl -->

<!-- CARROT:SETTING:END AutoTurnControl -->
