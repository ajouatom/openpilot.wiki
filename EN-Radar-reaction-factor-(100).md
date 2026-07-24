<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_LEAD" param="RadarReactionFactor" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Radar reaction factor (100)%

**Menu:** Driving \> Cruise & Gap \> Lead Response

---

<!-- CARROT:SETTING:BEGIN RadarReactionFactor -->
<a id="RadarReactionFactor"></a>

## Radar reaction factor (100)%

`RadarReactionFactor`

Lower value: faster response to lead car

<!-- CARROT:AUTO:BEGIN RadarReactionFactor -->
<!-- CARROT:AUTO:SOURCE facts="0623922821f08ad1b5c42e92b94c2d519e3c2b439f81e77c41c47ec4826a5ab3" semantic="66c4d931bea9264885fc2d8e0898f57fdf0257d158430494c19c613b707466f7" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `100%`
- **Range:** `0%` ~ `200%`
- **Step:** `1`
- **Display unit:** `%`
- **Menu:** Driving \> Cruise & Gap \> Lead Response
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END RadarReactionFactor -->

<!-- CARROT:MANUAL:BEGIN RadarReactionFactor -->
<!-- CARROT:REVIEW reviewed-for="66c4d931bea9264885fc2d8e0898f57fdf0257d158430494c19c613b707466f7" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Lower value: faster response to lead car.

- **Higher:** Makes lead-vehicle response more gradual.
- **Lower:** Responds faster to lead changes.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Compare response onset and ride comfort under the same lead-vehicle acceleration or deceleration condition.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/cruise-gap.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END RadarReactionFactor -->

<!-- CARROT:SETTING:END RadarReactionFactor -->
