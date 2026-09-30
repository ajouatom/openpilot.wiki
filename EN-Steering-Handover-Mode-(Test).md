<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_FEEL" param="SteerHandoverMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Steering Handover Mode (Test)

**Menu:** Driving \> Steering \> Steering Feel

---

<!-- CARROT:SETTING:BEGIN SteerHandoverMode -->
<a id="SteerHandoverMode"></a>

## Steering Handover Mode (Test)

`SteerHandoverMode`

Hyundai/Kia/Genesis angle-control vehicles only. 0: Existing behavior (default); 1: Limited recovery using steering-error and driver-force levels and convergence; 2: Begin limited recovery on a rapid force decline, then restore the torque ceiling faster for smaller steering error after low force is confirmed; 3: Combine 1 and 2. Mode 1 tolerates small error fluctuations and pauses or gently reduces recovery when convergence is unclear. Mode 2 does not block recovery solely for large error or change the target angle. Strong renewed intervention yields quickly. Mode 3 prioritizes abrupt release without adding increases. Force trends cannot establish hand-contact release or handover intent. Changes apply at roughly half-second intervals and reset experimental history. Vehicle steering feel is unvalidated. Change settings while parked and compare only in controlled tests.

<!-- CARROT:AUTO:BEGIN SteerHandoverMode -->
<!-- CARROT:AUTO:SOURCE facts="411e5cceb4ba852ab033989e6fe0c8b00441a971ab9181f311aa0f917b475c02" semantic="4ac7a32dc104bbeb915ecbb955f39b3fe889188852918bdb82a025bf53ea9cd9" review="needs_review" -->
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
