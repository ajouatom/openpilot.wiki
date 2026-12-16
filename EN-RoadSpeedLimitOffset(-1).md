<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_LIMIT" param="AutoRoadSpeedLimitOffset" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# RoadSpeedLimitOffset(-1)

**Menu:** Driving \> Speed & Decel \> Speed Limit

---

<!-- CARROT:SETTING:BEGIN AutoRoadSpeedLimitOffset -->
<a id="AutoRoadSpeedLimitOffset"></a>

## RoadSpeedLimitOffset(-1)

`AutoRoadSpeedLimitOffset`

-1: Off 0 or more: Add to the road speed limit

<!-- CARROT:AUTO:BEGIN AutoRoadSpeedLimitOffset -->
<!-- CARROT:AUTO:SOURCE facts="f9f10493b1cfcbbeeebd62ec756f65e225899e49eccba800c03df9de42ec6690" semantic="fad9e9c0c4ec5d230a18a4b6c806137bdd721167d55f0c74cd227d83d3ac7afc" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `-1km/h`
- **Range:** `-1km/h` ~ `100km/h`
- **Step:** `1`
- **Display unit:** `km/h`
- **Menu:** Driving \> Speed & Decel \> Speed Limit
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoRoadSpeedLimitOffset -->

<!-- CARROT:MANUAL:BEGIN AutoRoadSpeedLimitOffset -->
<!-- CARROT:REVIEW reviewed-for="4e35d5a4d2ce2702b10b336d7e982781e60ea48724b8f97f29540fa36a14137d" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

RoadLimitSpeed+Set Value.

- **Higher:** Moves the correction in the positive direction.
- **Lower:** Moves it in the negative direction.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Check the new target speed and transition timing on the same section where the road speed limit changes.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="NOTE" -->
> [!NOTE]
> `-1` disables road-speed-limit-based target calculation.
<!-- CARROT:NOTICE:END -->

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md)

With metric mode off, web display, numeric entry and +/− use mph. Entries are rounded to existing storage precision and redisplayed. Description examples retain their explicitly stated units. Existing saved values and profiles are not migrated.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoRoadSpeedLimitOffset -->

<!-- CARROT:SETTING:END AutoRoadSpeedLimitOffset -->
