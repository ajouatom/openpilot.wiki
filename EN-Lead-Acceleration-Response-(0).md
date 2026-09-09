<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Lead Acceleration Response (0)

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## Lead Acceleration Response (0)

`LeadAccelResponse`

Sets lead-start and acceleration response at every following-distance level. Levels 1–3 soften small changes and response near the target gap; level 4 is quick, while level 5 keeps the existing immediate maximum response. Levels 1–4 ramp boost entry over 0.80/0.60/0.40/0.15 seconds and reduce it immediately when the input weakens. At full boost, aChangeCost is 190/170/130/36/10 and jerk cost is 95/85/70/35/15% of the existing value. Levels 3–5 also work with a cruise source and a stable radar lead; levels 4–5 prioritize the selected TFollowGap during lead acceleration. Reaching the target gap, ending lead acceleration or excessive closing speed immediately removes the boost. No acceleration is added after MPC; CruiseMaxVals, curve, cut-in and danger-distance limits remain intact. Lane-change starting and finishing disable the boost and the level 4–5 TF exception.

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="3a0edd5cad3acbb79811dc2736b4bd5f97c03bdc8632c4fbb477d5f38cf855e0" semantic="2f0913f9a9623a985c15f39a63802e7007818c374e3892491e7b8ae0626be185" review="needs_review" -->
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
<!-- CARROT:REVIEW reviewed-for="25482ccb4a27e4afd689397ead6f7cb8fbdc8fd67e0b6313e9acc12b57916f80" reviewed-at="2026-09-08T22:51:07.209617+00:00" -->
<!-- CARROT:MANUAL:END LeadAccelResponse -->

<!-- CARROT:SETTING:END LeadAccelResponse -->
