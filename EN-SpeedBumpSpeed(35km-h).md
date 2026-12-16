<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_BUMP" param="AutoNaviSpeedBumpSpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# SpeedBumpSpeed(35km/h)

**Menu:** Driving \> Speed & Decel \> Speed Bump

---

<!-- CARROT:SETTING:BEGIN AutoNaviSpeedBumpSpeed -->
<a id="AutoNaviSpeedBumpSpeed"></a>

## SpeedBumpSpeed(35km/h)

`AutoNaviSpeedBumpSpeed`

Target speed over a speed bump.

<!-- CARROT:AUTO:BEGIN AutoNaviSpeedBumpSpeed -->
<!-- CARROT:AUTO:SOURCE facts="8c4c1655cc350b8afe4384c0d6200fd5a0bd3c3f7251349b9a94b3b8e6c98d9a" semantic="9493c5581ef0557ef5378f2a68e73297235bb2cbb551fc51426d550288754c34" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `35km/h`
- **Range:** `10km/h` ~ `100km/h`
- **Step:** `5`
- **Display unit:** `km/h`
- **Menu:** Driving \> Speed & Decel \> Speed Bump
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoNaviSpeedBumpSpeed -->

<!-- CARROT:MANUAL:BEGIN AutoNaviSpeedBumpSpeed -->
<!-- CARROT:REVIEW reviewed-for="f2f0361ff03c1cf9dab3e3e9dbbd9e6353118fe6de59f64759f708d81ec23587" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Sets the target speed used for speed-bump deceleration.

- **Higher:** Raises the target crossing speed.
- **Lower:** Lowers the target crossing speed.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Use the same speed-bump section to verify the deceleration completion point and crossing speed.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md)

With metric mode off, web display, numeric entry and +/− use mph. Entries are rounded to existing storage precision and redisplayed. Description examples retain their explicitly stated units. Existing saved values and profiles are not migrated.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoNaviSpeedBumpSpeed -->

<!-- CARROT:SETTING:END AutoNaviSpeedBumpSpeed -->
