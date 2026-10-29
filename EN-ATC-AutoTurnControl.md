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
<!-- CARROT:AUTO:SOURCE facts="17f068dbd2124bf05d124a269654645dbad0496bba59917db00852103e370ee0" semantic="58458e90d4761aa634870cc02797cd8fb5a9471568f5abcc919b09f281813461" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `3`
- **Step:** `1`
- **Menu:** Driving \> Steering \> Lane Change (Auto Turn)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoTurnControl -->

<!-- CARROT:MANUAL:BEGIN AutoTurnControl -->
<!-- CARROT:REVIEW reviewed-for="58458e90d4761aa634870cc02797cd8fb5a9471568f5abcc919b09f281813461" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

0: Off. 1: ATC lane changes/turns. 2: ATC lane changes/turns and speed control. 3: Speed control only.

Lane-change preparation is announced for both fork and ATC left/right preparation transitions. Preparation is independent of the 250m add-on; actual steering still uses the existing lane, road-edge and side-object gates.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Enable the separate 250m right lane-change option in ATC details. It adds to modes 1 and 2 while preserving existing ATC turns/lane changes.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

On restart, retired mode 4 migrates to mode 1 with the add-on enabled. An already specified add-on value is preserved; speed control is not newly enabled.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END AutoTurnControl -->

<!-- CARROT:SETTING:END AutoTurnControl -->
