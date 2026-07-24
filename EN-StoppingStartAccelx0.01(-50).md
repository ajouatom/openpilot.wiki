<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_STOPGO" param="StoppingAccel" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# StoppingStartAccelx0.01(-50)

**Menu:** Driving \> Cruise & Gap \> Stop & Resume

---

<!-- CARROT:SETTING:BEGIN StoppingAccel -->
<a id="StoppingAccel"></a>

## StoppingStartAccelx0.01(-50)

`StoppingAccel`

stopping acceleration, 0: Traditional method

<!-- CARROT:AUTO:BEGIN StoppingAccel -->
<!-- CARROT:AUTO:SOURCE facts="d2ecc3833e4b2623c864bc5479772ddc5182e4e5c4ead3ff981177319a4a43b5" semantic="ca4f9932986a6c1860a13413543aea6606cb6ef34f2b928754d76b8924752f77" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `-50`
- **Range:** `-100` ~ `0`
- **Step:** `10`
- **Menu:** Driving \> Cruise & Gap \> Stop & Resume
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END StoppingAccel -->

<!-- CARROT:MANUAL:BEGIN StoppingAccel -->
<!-- CARROT:REVIEW reviewed-for="ca4f9932986a6c1860a13413543aea6606cb6ef34f2b928754d76b8924752f77" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

stopping acceleration.

- **Closer to `0`:** Moves toward the legacy stopping behavior.
- **More negative:** Requests stronger deceleration when entering a stop.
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
<!-- CARROT:MANUAL:END StoppingAccel -->

<!-- CARROT:SETTING:END StoppingAccel -->
