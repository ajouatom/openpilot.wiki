<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_LANECHANGE" param="AutoTurnControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC: AutoTurnControl

**Menu:** Driving \> Steering \> Lane Change (Auto Turn)

---

<!-- CARROT:SETTING:BEGIN AutoTurnControl -->
<a id="AutoTurnControl"></a>

## ATC: AutoTurnControl

`AutoTurnControl`

0: off, 1: lane change, 2: lane change + speed, 3: speed, 4: TBT right indicator trigger at an eligible lane-change speed AND within 250 metres, until the turn starts. Requires AutoBlinkerControl=2 and no torque confirmation. Checks BSD, rear corner gap \>=20m and a right lane; existing lane-change logic handles lamp feedback.

<!-- CARROT:AUTO:BEGIN AutoTurnControl -->
<!-- CARROT:AUTO:SOURCE facts="214b3039af8ee79014b5ab5a582a6e83bf8a30ffda3a502f908c6e9658d131c1" semantic="171bd3d28ba9fc32f0b4656f2e324a2b7c90b67e8509e4b3ad2e537f80eb687c" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** `0`
- **Range:** `0` ~ `4`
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
