<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_FEEL" param="SteerHandoverMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Steering Handover Mode (Test)

**Menu:** Driving \> Steering \> Steering Feel

---

<!-- CARROT:SETTING:BEGIN SteerHandoverMode -->
<a id="SteerHandoverMode"></a>

## Steering Handover Mode (Test)

`SteerHandoverMode`

Choose how steering authority recovers after driver intervention. 0 · Existing behavior (default) 1 · Limited recovery as steering error and driver effort converge 2 · After abrupt release, recover faster with small error and slower with large error 3 · Combine modes 1 and 2 Strong renewed intervention yields quickly. Target steering angles stay unchanged. Hyundai/Kia/Genesis angle-control vehicles only. Changes apply within about 0.5 seconds. Vehicle steering feel is unvalidated. Change settings while parked and test in a controlled environment.

<!-- CARROT:AUTO:BEGIN SteerHandoverMode -->
<!-- CARROT:AUTO:SOURCE facts="7a7dc8729d455365f9126e977233396909aa4610fec0c121a34a31a86c6d0d29" semantic="0d1c575b6bc61834a13dfde8989c6c13b44c21d04c794d23fb38cb5dce700f2c" review="needs_review" -->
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
