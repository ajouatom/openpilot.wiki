<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_LONGTUNE" param="LongActuatorDelay" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# LongActuatorDelay(20)x0.01

**Menu:** Driving \> Cruise & Gap \> Accel/Brake Tuning

---

<!-- CARROT:SETTING:BEGIN LongActuatorDelay -->
<a id="LongActuatorDelay"></a>

## LongActuatorDelay(20)x0.01

`LongActuatorDelay`

Higher values start acceleration and braking earlier.

<!-- CARROT:AUTO:BEGIN LongActuatorDelay -->
<!-- CARROT:AUTO:SOURCE facts="05d9409d74adeb6a95be02ee9e82fcdd165a688a36773184f3aaa3de59df9a68" semantic="1a473a732b9a25c44e2bec22abbe437620c06f3b49429bdaa81c4734d952db64" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `20`
- **Range:** `0` ~ `200`
- **Step:** `5`
- **Menu:** Driving \> Cruise & Gap \> Accel/Brake Tuning
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LongActuatorDelay -->

<!-- CARROT:MANUAL:BEGIN LongActuatorDelay -->
<!-- CARROT:REVIEW reviewed-for="83f945e2bbe7928bc6258df845c0f2c9ea2701fa8ecf7a6225873c62d3a181cc" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Compensates for delay between acceleration or braking requests and vehicle response.

- **Higher:** Assumes more longitudinal delay and requests target changes earlier.
- **Lower:** Reduces longitudinal lead compensation.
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
<!-- CARROT:MANUAL:END LongActuatorDelay -->

<!-- CARROT:SETTING:END LongActuatorDelay -->
