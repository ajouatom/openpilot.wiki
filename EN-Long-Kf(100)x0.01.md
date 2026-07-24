<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_LONGTUNE" param="LongTuningKf" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Long Kf(100)x0.01

**Menu:** Driving \> Cruise & Gap \> Accel/Brake Tuning

---

<!-- CARROT:SETTING:BEGIN LongTuningKf -->
<a id="LongTuningKf"></a>

## Long Kf(100)x0.01

`LongTuningKf`

Longitudinal Feedforward Correction — HKG: 100 Recommended

<!-- CARROT:AUTO:BEGIN LongTuningKf -->
<!-- CARROT:AUTO:SOURCE facts="bd302f247a7725e930767b0bd9483aede1fea7d107f73c893535e4a2f0b71e80" semantic="5004472e38cc756bb604a5a4c35d40c315d3860b6ccf2456ed9d47b5c36e5262" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0`
- **Range:** `0` ~ `200`
- **Step:** `5`
- **Menu:** Driving \> Cruise & Gap \> Accel/Brake Tuning
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LongTuningKf -->

<!-- CARROT:MANUAL:BEGIN LongTuningKf -->
<!-- CARROT:REVIEW reviewed-for="5004472e38cc756bb604a5a4c35d40c315d3860b6ccf2456ed9d47b5c36e5262" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Sets the longitudinal feedforward coefficient applied to predicted acceleration requests.

- **Higher:** Increases the contribution of this longitudinal-control term.
- **Lower:** Reduces that contribution.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Use small, one-at-a-time changes for the same target-speed transition and compare overshoot, oscillation, and response delay.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> Incorrect values can reduce steering or longitudinal stability and comfort. Change one item in small steps and restore the default if behavior becomes abnormal.
<!-- CARROT:NOTICE:END -->

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/cruise-gap.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END LongTuningKf -->

<!-- CARROT:SETTING:END LongTuningKf -->
