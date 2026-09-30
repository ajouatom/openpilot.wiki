<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_FEEL" param="SteerHandoverMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Steering Handover Mode (Test)

**Menu:** Driving \> Steering \> Steering Feel

---

<!-- CARROT:SETTING:BEGIN SteerHandoverMode -->
<a id="SteerHandoverMode"></a>

## Steering Handover Mode (Test)

`SteerHandoverMode`

Hyundai/Kia/Genesis angle-control vehicles only. 0: Existing behavior (default); 1: Limited recovery using steering error and driver-force trends; 2: Faster recovery after confirmed abrupt force release; 3: Combine 1 and 2. Mode 3 prioritizes confirmed release without adding both increases. Mode 1 reduces its ceiling with stronger force and withdraws extra recovery on opposing/increasing force, growing error or no response. Mode 2 requires sustained low force and small steering error; it does not jump to full authority. This does not detect hand contact release or establish handover intent. Changes apply at roughly half-second intervals and reset experimental history. Vehicle steering feel is unvalidated. Change settings while parked and compare only in controlled tests.

<!-- CARROT:AUTO:BEGIN SteerHandoverMode -->
<!-- CARROT:AUTO:SOURCE facts="ae57e122a07a963b7c5eda1202d633be043469d705ed63458637f33318399379" semantic="e240177f3742048a45b0e9010cb5bdb3532a98bd022bbc06ebe629a724632b63" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** 0: Existing (`0`)
- **Range:** 0: Existing (`0`) ~ 3: Combined 1+2 (`3`)
- **Step:** `1`
- **Options:** `0` 0: Existing, `1` 1: Convergence recovery, `2` 2: Abrupt-release recovery, `3` 3: Combined 1+2
- **Menu:** Driving \> Steering \> Steering Feel
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END SteerHandoverMode -->

<!-- CARROT:MANUAL:BEGIN SteerHandoverMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END SteerHandoverMode -->

<!-- CARROT:SETTING:END SteerHandoverMode -->
