<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="TFollowDecelBoost" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Deceleration Gap Margin (50%)

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN TFollowDecelBoost -->
<a id="TFollowDecelBoost"></a>

## Deceleration Gap Margin (50%)

`TFollowDecelBoost`

Temporarily increases the target gap while slowing behind a lead vehicle. Higher values leave more space during deceleration.

<!-- CARROT:AUTO:BEGIN TFollowDecelBoost -->
<!-- CARROT:AUTO:SOURCE facts="ebe60b37079e931ecb0f2021fc125ddd4537e058973540a2d9fa21c4aa4ba330" semantic="0bbe11783cd3c5031d084a6ba97daacd45878c21cc05e44a704c3fe522c64cd6" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `50%`
- **Range:** `0%` ~ `100%`
- **Step:** `10`
- **Display unit:** `%`
- **Menu:** Driving \> Cruise & Gap \> Follow Gap
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TFollowDecelBoost -->

<!-- CARROT:MANUAL:BEGIN TFollowDecelBoost -->
<!-- CARROT:REVIEW reviewed-for="9493dd0ff4befe5e35ffc436bcbc535b10b46aca8cdbdf1fb36175790b4e10b7" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Extra t_follow boost ratio during deceleration. Higher values keep more following distance while slowing down.

- **Higher:** Adds more time gap during deceleration.
- **Lower:** Reduces the extra deceleration gap.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

At the same speed and lead-vehicle condition, compare the displayed gap level with the maintained following interval.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/cruise-gap.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END TFollowDecelBoost -->

<!-- CARROT:SETTING:END TFollowDecelBoost -->
