<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_FEEL" param="SteerOverrideRecoverySec" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Steer Override Recovery Time(0)

**Menu:** Driving \> Steering \> Steering Feel

---

<!-- CARROT:SETTING:BEGIN SteerOverrideRecoverySec -->
<a id="SteerOverrideRecoverySec"></a>

## Steer Override Recovery Time(0)

`SteerOverrideRecoverySec`

Time for steering torque to recover fully after driver override. 0 uses automatic recovery based on road confidence; set 50 for a fixed 0.50-second recovery.

<!-- CARROT:AUTO:BEGIN SteerOverrideRecoverySec -->
<!-- CARROT:AUTO:SOURCE facts="2e30e2c72760e0b6fbe4593829e85589a3c47c31faa866471ea43954e4532299" semantic="550b2348b3ad6b475bf8fe844de20cff1b5a3256aa43c6b830204e72dd743199" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0`
- **Range:** `0` ~ `300`
- **Step:** `5`
- **Menu:** Driving \> Steering \> Steering Feel
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END SteerOverrideRecoverySec -->

<!-- CARROT:MANUAL:BEGIN SteerOverrideRecoverySec -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END SteerOverrideRecoverySec -->

<!-- CARROT:SETTING:END SteerOverrideRecoverySec -->
