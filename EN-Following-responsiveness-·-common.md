<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Following responsiveness · common

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## Following responsiveness · common

`LeadAccelResponse`

0: No acceleration boost 1–5: Higher values follow more quickly Eco caps response at 2. Safe, Normal and High keep the selected level.

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="9ba1e17128a1cd876c0efdd6743007014cf08e8c6279ce5de2dded52fe9941a0" semantic="70336c8ba64d5c4e9a26ab98144a6d12657a9fbbfac91488fd2370cc9fc12748" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** 0 Relaxed recovery (`0`)
- **Range:** 0 Relaxed recovery (`0`) ~ 5 Maximum follow (test) (`5`)
- **Step:** `1`
- **Options:** `0` 0 Relaxed recovery, `1` 1 Most gradual, `2` 2 Gentle follow, `3` 3 Balanced follow, `4` 4 Urgent follow, `5` 5 Maximum follow (test)
- **Menu:** Driving \> Cruise & Gap \> Follow Gap
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadAccelResponse -->

<!-- CARROT:MANUAL:BEGIN LeadAccelResponse -->
<!-- CARROT:REVIEW reviewed-for="70336c8ba64d5c4e9a26ab98144a6d12657a9fbbfac91488fd2370cc9fc12748" reviewed-at="2026-12-22T00:49:08.092148+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Applies to cruise gaps set to Use common. Lower levels recover spacing more gradually; higher levels follow faster. Controls acceleration boost and recovery of extra headroom.

After resolving the common or gap-specific response, Eco caps it at 2. Safe, Normal and High retain the selected level. Stored values remain unchanged.

Additional headroom at levels 0–4 has a distance-limited hold. Reference D is speed × base TF + configured stopping distance, excluding extra headroom.

- Up to 1.2D: existing hold/recovery conditions apply.
- From 1.2D to 1.5D: the retained envelope and replenishment rate decrease while low-speed recovery restrictions ease.
- At or above 1.5D: recover at the selected level’s rate even for a pulling-away or stopped lead.

This does not erase the allowance instantly or directly add acceleration. Level 5 bypasses this opening-gap allowance. The controller does not store the gap at the onset of braking.

With ample measured and predicted reserve, the comfort TF reference can temporarily decrease by up to 0.4 seconds with a 0.7-second reference floor. This automatic adjustment leaves saved settings and physical-obstacle constraints unchanged; it is not a brake cap or guaranteed safe headway. Actual vehicle clearance and comfort remain unvalidated.
At gap 1 with response 5, sustained crawling behind the same lead can reduce the comfort reference by up to 0.5 m when clearance permits. This adjustment ends at standstill. Signal holds remain active.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Every response level uses TF with speed and driving-mode adjustments. The former levels 4–5 TF bypass is removed. Required braking and existing acceleration limits remain active.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END LeadAccelResponse -->

<!-- CARROT:SETTING:END LeadAccelResponse -->
