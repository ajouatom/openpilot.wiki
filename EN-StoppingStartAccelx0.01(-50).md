<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_STOPGO" param="StoppingAccel" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# StoppingStartAccelx0.01(-50)

**Menu:** Driving \> Cruise & Gap \> Stop & Resume

---

<!-- CARROT:SETTING:BEGIN StoppingAccel -->
<a id="StoppingAccel"></a>

## StoppingStartAccelx0.01(-50)

`StoppingAccel`

Adjust stopping acceleration. Hyundai, Kia, and Genesis automatically change 0 to -50 when vehicle control initializes after boot. For other brands, 0 uses the traditional method.

<!-- CARROT:AUTO:BEGIN StoppingAccel -->
<!-- CARROT:AUTO:SOURCE facts="c1daa22caea292d004fa95f67391033512e7bbbd5716346452356ad3bcadc8a7" semantic="cc8decc89cac890e01e467b790c42648ab424f6bf9f6bcb2037bdf3cb6eb835e" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `-50`
- **Range:** `-100` ~ `0`
- **Step:** `10`
- **Menu:** Driving \> Cruise & Gap \> Stop & Resume
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END StoppingAccel -->

<!-- CARROT:MANUAL:BEGIN StoppingAccel -->
<!-- CARROT:REVIEW reviewed-for="cc8decc89cac890e01e467b790c42648ab424f6bf9f6bcb2037bdf3cb6eb835e" reviewed-at="2026-09-06T04:36:53+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Hyundai, Kia, and Genesis restore a saved `0` to `-50` when vehicle control initializes after boot and preserve existing negative values. Other brands use their vehicle-specific legacy stopping target for `0`.

- **Closer to `0` within the negative range:** Weakens the stopped-state brake target.
- **More negative:** Allows earlier stop-state entry and a stronger stopping brake target.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

If `0` is saved again on Hyundai, Kia, or Genesis, it is corrected at the next vehicle-control initialization. When adjusting, check final stop position and restart response under the same lead-vehicle stop-and-go condition.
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
