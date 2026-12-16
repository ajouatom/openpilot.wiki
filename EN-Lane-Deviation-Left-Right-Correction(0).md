<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_CENTER" param="PathOffset" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Lane Deviation Left/Right Correction(0)

**Menu:** Driving \> Steering \> Centering

---

<!-- CARROT:SETTING:BEGIN PathOffset -->
<a id="PathOffset"></a>

## Lane Deviation Left/Right Correction(0)

`PathOffset`

Lane mode offset. Negative moves left, positive moves right.

<!-- CARROT:AUTO:BEGIN PathOffset -->
<!-- CARROT:AUTO:SOURCE facts="b17e7b7e2c192887c27595625437928c9340e94f3b3d22b79e0756988ee1d812" semantic="a94ffafdfd937475ef6d7cb454e38ca5709d47c383554cc8dee9bee3fdfb2d5a" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0cm`
- **Range:** `-150cm` ~ `150cm`
- **Step:** `1`
- **Display unit:** `cm`
- **Menu:** Driving \> Steering \> Centering
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END PathOffset -->

<!-- CARROT:MANUAL:BEGIN PathOffset -->
<!-- CARROT:REVIEW reviewed-for="81aef93bf00308504aceb19384c7229c79421ee80c58f4397de30e222059d1d7" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

LaneMode only — (-)Left / (+)Right.

- **Negative:** Moves the target path left.
- **Positive:** Moves the target path right.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Evaluate on a flat, straight road at a steady speed, changing one step at a time and comparing whether left/right bias is reduced.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

With metric mode off, web display, numeric entry and +/− use ft. Entries are rounded to existing storage precision and redisplayed. Description examples retain their explicitly stated units. Existing saved values and profiles are not migrated.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END PathOffset -->

<!-- CARROT:SETTING:END PathOffset -->
