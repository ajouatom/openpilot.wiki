<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_STOPGO" param="AChangeCostStarting" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# AChangeCostStarting

**Menu:** Driving \> Cruise & Gap \> Stop & Resume

---

<!-- CARROT:SETTING:BEGIN AChangeCostStarting -->
<a id="AChangeCostStarting"></a>

## AChangeCostStarting

`AChangeCostStarting`

Limit acceleration from a stop. 0: Quick start

<!-- CARROT:AUTO:BEGIN AChangeCostStarting -->
<!-- CARROT:AUTO:SOURCE facts="7e343c74b8de686f9d4dc7b46de119b3cfe59d69bfdfeaa5f595642f720d34e4" semantic="8281d357af99b6dfa5bf3e30b7614ca33ef124caad6ad8245e463e0cb1e553a0" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `10`
- **Range:** `0` ~ `200`
- **Step:** `10`
- **Menu:** Driving \> Cruise & Gap \> Stop & Resume
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AChangeCostStarting -->

<!-- CARROT:MANUAL:BEGIN AChangeCostStarting -->
<!-- CARROT:REVIEW reviewed-for="66fd2bf8a16210234cb0ec52d03ef432cc413d2ec880fd815f8fb436da528c88" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Adjusts the acceleration-change penalty during launch.

- **Higher:** Penalizes acceleration change more during launch.
- **Lower:** Allows faster launch acceleration.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Adjust one item at a time under the same lead-vehicle stop-and-go condition, checking final stop position and restart response.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> Incorrect values can reduce steering or longitudinal stability and comfort. Change one item in small steps and restore the default if behavior becomes abnormal.
<!-- CARROT:NOTICE:END -->

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/cruise-gap.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AChangeCostStarting -->

<!-- CARROT:SETTING:END AChangeCostStarting -->
