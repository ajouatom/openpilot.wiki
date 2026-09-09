<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Lead Acceleration Response (0)

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## Lead Acceleration Response (0)

`LeadAccelResponse`

Sets lead-start and acceleration response at every following-distance level. Levels 1–3 soften small changes and response near the target gap; level 4 is quick, while level 5 keeps the existing immediate maximum response. Levels 1–4 ramp boost entry over 0.80/0.60/0.40/0.15 seconds and reduce it immediately when the input weakens. At full boost, aChangeCost is 190/170/130/36/10 and jerk cost is 95/85/70/35/15% of the existing value. Levels 3–5 also work with a cruise source and a stable radar lead; levels 4–5 prioritize the selected TFollowGap during lead acceleration. Reaching the target gap, ending lead acceleration or excessive closing speed immediately removes the boost. No acceleration is added after MPC; CruiseMaxVals, curve, cut-in and danger-distance limits remain intact. Lane-change starting and finishing disable the boost and the level 4–5 TF exception. Levels 1–4 add temporary clearance to the MPC distance preference while approaching a slower lead, with more allowance at lower levels. Levels 0 and 5 add no approach preference. The allowance disappears at matched speed, retaining the existing TF reference. Extra allowance fades when substantial braking is already needed, such as a nearby stationary lead; existing braking constraints remain active. In Safe mode, levels 4–5 retain existing launch response and boost entry. Only when ego out-accelerates the lead while catching the target gap does the future positive-acceleration ceiling taper. Renewed lead acceleration or sufficient opening gap removes the extra restriction. No new gap allowance is added; existing Safe acceleration limits, TF processing and braking limits remain active.

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="4d590d13ea6ef10bec7fa1d46a8e855a5c4b18eef9b2de709e56674bcc13a331" semantic="800b4964644a18c0032ca308130abdc798af7db0e1674cff682d4e708e7d45e1" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** Disabled (`0`)
- **Range:** Disabled (`0`) ~ 5 Maximum follow (test) (`5`)
- **Step:** `1`
- **Options:** `0` Disabled, `1` 1 Most gradual, `2` 2 Gentle follow, `3` 3 Balanced follow, `4` 4 Urgent follow, `5` 5 Maximum follow (test)
- **Menu:** Driving \> Cruise & Gap \> Follow Gap
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadAccelResponse -->

<!-- CARROT:MANUAL:BEGIN LeadAccelResponse -->
<!-- CARROT:REVIEW reviewed-for="800b4964644a18c0032ca308130abdc798af7db0e1674cff682d4e708e7d45e1" reviewed-at="2026-09-09T10:04:06.508362+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Adjusts response to a lead starting or accelerating. Lower levels soften small acceleration changes and response near the target gap, with gradual boost entry. Higher levels follow more quickly; the maximum level retains the existing immediate maximum response.

Lead braking, insufficient gap, excessive closing speed or target loss immediately remove the boost. Lane-change starting and finishing also disable it. The upper two levels retain selected-TF priority conditions, and existing distance and acceleration limits remain active.
While closing on a slower lead, lower levels add more temporary clearance to the MPC distance preference. Levels 1–4 remove this allowance at matched speed; levels 0 and 5 add no approach preference.

Allowance ramps in for a new lead and fades when substantial braking is already needed, such as a nearby stationary vehicle. Existing TF, physical lead positions and danger constraints remain active; this does not limit braking to a fixed gentle value.
In Safe mode, levels 4–5 retain existing launch response and boost entry. Only when ego out-accelerates the lead while catching the target gap does the future positive-acceleration ceiling taper. Renewed lead acceleration or sufficient opening gap removes the extra restriction. No new gap allowance is added; existing Safe acceleration limits, TF processing and braking limits remain active.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Start at a lower level when evaluating comfortable following, then adjust one level at a time. The maximum level adds no acceleration-boost entry delay.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:MANUAL:END LeadAccelResponse -->

<!-- CARROT:SETTING:END LeadAccelResponse -->
