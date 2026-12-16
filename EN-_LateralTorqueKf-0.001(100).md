<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_TORQUE_COEFF" param="LateralTorqueKf" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# \_LateralTorqueKf\*0.001(100)

**Menu:** Driving \> Steering \> Advanced Torque \> Torque Coefficients

---

<!-- CARROT:SETTING:BEGIN LateralTorqueKf -->
<a id="LateralTorqueKf"></a>

## \_LateralTorqueKf\*0.001(100)

`LateralTorqueKf`

Anticipate steering demand with feedforward.

<!-- CARROT:AUTO:BEGIN LateralTorqueKf -->
<!-- CARROT:AUTO:SOURCE facts="96ce6248c339ec9eb23c91c533b4b921ce85799ad253d5ef759356de7da6b1a0" semantic="fe865620bb3e739e8b828236527c57ce37214511277e1a71379d85dc3a041d8e" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `100`
- **Range:** `0` ~ `200`
- **Step:** `1`
- **Menu:** Driving \> Steering \> Advanced Torque \> Torque Coefficients
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LateralTorqueKf -->

<!-- CARROT:MANUAL:BEGIN LateralTorqueKf -->
<!-- CARROT:REVIEW reviewed-for="ea6d27099c3e8610130f74384cd9fe8bee6c2a22a6291c942b50541fc25fcd81" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Sets the feedforward coefficient applied to predicted steering torque.

- **Higher:** Increases the contribution of this torque-control term.
- **Lower:** Reduces that contribution.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

On torque-control vehicles, change one coefficient in small steps and compare torque during straight-line return, gentle curves, and driver override.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> Incorrect values can reduce steering or longitudinal stability and comfort. Change one item in small steps and restore the default if behavior becomes abnormal.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END LateralTorqueKf -->

<!-- CARROT:SETTING:END LateralTorqueKf -->
