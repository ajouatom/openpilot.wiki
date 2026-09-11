<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Lead Acceleration Response (0)

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## Lead Acceleration Response (0)

`LeadAccelResponse`

Sets lead-start and acceleration response at every following-distance level. Levels 1–3 soften small changes and response near the target gap; level 4 is quick, while level 5 keeps the existing immediate maximum response. Levels 1–4 ramp boost entry over 0.80/0.60/0.40/0.15 seconds and reduce it immediately when the input weakens. At full boost, aChangeCost is 190/170/130/36/10 and jerk cost is 95/85/70/35/15% of the existing value. Levels 3–5 also work with a cruise source and a stable radar lead; levels 4–5 prioritize the selected TFollowGap during lead acceleration. Reaching the target gap, ending lead acceleration or excessive closing speed immediately removes the boost. No acceleration is added after MPC; CruiseMaxVals, curve, cut-in and danger-distance limits remain intact. Lane-change starting and finishing disable the boost and the level 4–5 TF exception. Levels 0–4 initially capture half the excess over the base following distance when acquiring a radar lead. Subsequent capture accepts only candidate increases supported by newly measured gap opening; the same headroom cannot refill the allowance repeatedly. Base TF plus extra TF is capped at 2.5 seconds without reducing a larger base TF. Two filter stages smooth the recovery rate, most gradually at level 0. MPC predicts future headroom with the same capture and recovery rules. A stopped lead retains it; a slow lead recovers it more slowly. Level 5 adds no extra TF. This replaces the previous relative-closing-speed distance allowance rather than stacking with it. In Safe mode, levels 4–5 retain existing launch response and boost entry. Only when ego out-accelerates the lead while catching the target gap does the future positive-acceleration ceiling taper. Renewed lead acceleration or sufficient opening gap removes the extra restriction. This Safe acceleration limiter itself adds no gap allowance; existing Safe acceleration limits, TF processing and braking limits remain active. Deceleration preview operates independently of the response level. During active control, remaining correction releases progressively when relative acceleration eases or the lead switches between radar and vision or disappears. Accelerator or brake intervention and longitudinal control exit clear it immediately.

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="3b43734a17ac6139a8482e23e58b0f7d5bf7a5199b2051a945c6207d94b52c07" semantic="75849d33c5333e24a642f0c93e4e8bd1939705898a0fd01d344079a2c9782755" review="needs_review" -->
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
<!-- CARROT:REVIEW reviewed-for="75849d33c5333e24a642f0c93e4e8bd1939705898a0fd01d344079a2c9782755" reviewed-at="2026-09-11T22:54:04.665302+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Lower levels recover gap headroom more slowly; higher levels respond more actively to lead acceleration. Level 0 disables acceleration boost and gives the most gradual recovery; level 5 retains maximum follow without extra TF.

Levels 0–4 initially capture half the excess over the base target, then accept only candidate increases supported by new measured gap growth. The same headroom cannot refill the allowance repeatedly, and two filter stages smooth its recovery rate.

MPC predicts future headroom with the same capture and recovery rules. Acquiring a new lead also uses an entry curve with a smooth beginning and end.

A brief lead-acceleration lull after departure does not stop capture while the gap keeps opening. Extra TF holds for a stopped lead and recovers slowly for a slow lead.

Levels 1–4 enter acceleration boost gradually. Levels 4–5 prioritize the selected gap while the lead accelerates and the gap opens, retaining the existing Safe-mode positive-acceleration limiter.

Deceleration preview operates independently of the response level. During active control, remaining correction releases progressively when relative acceleration eases or the lead switches between radar and vision or disappears. Accelerator or brake intervention and longitudinal control exit clear it immediately.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Keep driving mode and base following gap fixed and compare one level at a time. Check launch delay, approach deceleration and gap recovery after matching speed together.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Extra TF changes only the MPC comfort reference. It replaces the old approach allowance while retaining physical lead positions, existing braking constraints and acceleration limits.

[Detailed lead-response guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/cruise-gap.md#lead-response)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END LeadAccelResponse -->

<!-- CARROT:SETTING:END LeadAccelResponse -->
