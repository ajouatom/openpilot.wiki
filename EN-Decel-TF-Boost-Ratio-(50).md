<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="TFollowDecelBoost" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Decel TF Boost Ratio (50)

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN TFollowDecelBoost -->
<a id="TFollowDecelBoost"></a>

## Decel TF Boost Ratio (50)

`TFollowDecelBoost`

Extra t\_follow boost ratio during deceleration. Higher values keep more following distance while slowing down.

<!-- CARROT:AUTO:BEGIN TFollowDecelBoost -->
<!-- CARROT:AUTO:SOURCE facts="aff37dbcdbda9f24f367b3268f3a9ae0733b6d8356754673b74cbd2f40a09796" semantic="9493dd0ff4befe5e35ffc436bcbc535b10b46aca8cdbdf1fb36175790b4e10b7" review="current" -->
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
