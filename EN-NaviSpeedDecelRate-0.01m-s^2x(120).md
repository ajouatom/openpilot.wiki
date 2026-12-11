<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CAMERA" param="AutoNaviSpeedDecelRate" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# NaviSpeedDecelRate 0.01m/s^2x(120)

**Menu:** Driving \> Speed & Decel \> Speed Camera

---

<!-- CARROT:SETTING:BEGIN AutoNaviSpeedDecelRate -->
<a id="AutoNaviSpeedDecelRate"></a>

## NaviSpeedDecelRate 0.01m/s^2x(120)

`AutoNaviSpeedDecelRate`

Used directly to calculate the approach curve for cameras and speed bumps. Neither stock nor external navigation adds a fixed two-second lead or scales this rate to 80%. The stored value is multiplied by 0.01 m/s², so 120 means 1.2 m/s². Lower values start slowing farther away; higher values start closer. Updating the software does not change an existing saved setting.

<!-- CARROT:AUTO:BEGIN AutoNaviSpeedDecelRate -->
<!-- CARROT:AUTO:SOURCE facts="08720f0922faf1daae7a19c81992273b194c01afbba118ef7b24fb90e56cd22c" semantic="2b2d203787dd3f84992935752dd38b3855bff1ecef695d5c8f64392abaebae4a" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `120`
- **Range:** `50` ~ `300`
- **Step:** `10`
- **Menu:** Driving \> Speed & Decel \> Speed Camera
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoNaviSpeedDecelRate -->

<!-- CARROT:MANUAL:BEGIN AutoNaviSpeedDecelRate -->
<!-- CARROT:REVIEW reviewed-for="2b2d203787dd3f84992935752dd38b3855bff1ecef695d5c8f64392abaebae4a" reviewed-at="2026-12-11T13:51:40+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The lower the value, the further away it decelerates.

- **Higher:** Decelerates more strongly over a shorter distance.
- **Lower:** Starts farther away with gentler deceleration.
Stock and external navigation cameras and bumps use the configured rate and completion margin directly. No fixed two-second lead or 80% rate scaling is added.

<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Change one item at a time on the same speed limit and camera type, comparing deceleration start, completion point, and passing speed.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoNaviSpeedDecelRate -->

<!-- CARROT:SETTING:END AutoNaviSpeedDecelRate -->
