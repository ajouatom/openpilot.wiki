<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Lead Acceleration Response (0)

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## Lead Acceleration Response (0)

`LeadAccelResponse`

Adjusts how the car follows a lead vehicle as it starts or speeds up. Lower levels close the gap more gradually; higher levels follow more quickly. Level 0 turns off the acceleration boost, and level 5 is the most responsive test setting.

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="86bb5f7b995a16c5972d59dac7ae6085e992e6cb0cda009cff9d95ada9be8939" semantic="ae7638a59cdf67eee0265c07ae987a6ec24dae95e958244c65af99eaf913b79c" review="current" -->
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
<!-- CARROT:REVIEW reviewed-for="ae7638a59cdf67eee0265c07ae987a6ec24dae95e958244c65af99eaf913b79c" reviewed-at="2026-09-11T23:22:11.803516+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Lower levels recover gap headroom more slowly; higher levels respond more actively to lead acceleration. Level 0 disables acceleration boost and gives the most gradual recovery; level 5 retains maximum follow without extra TF.

Levels 0–4 initially capture half the excess over the base target and hold or replenish headroom while the lead pulls away. When relative speed settles, two filter stages recover it gradually, preserving the applied TF rate of change across hold, replenishment and recovery.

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
