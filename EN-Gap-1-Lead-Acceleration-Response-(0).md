<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Gap 1 Lead Acceleration Response (0)

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## Gap 1 Lead Acceleration Response (0)

`LeadAccelResponse`

Sets MPC response to a lead starting or accelerating at following-distance level 1. Active aChangeCost by level is 170/130/80/36/10 and the additional multiplier on existing jerk cost is 95/80/60/35/15%. Levels 1–2 are mild, level 3 is brisk for everyday use, level 4 is urgent follow, and level 5 is maximum test follow. With a stable radar lead, levels 3/4/5 also operate when MPC source is cruise. No acceleration is added after MPC; CruiseMaxVals, curve, cut-in, and danger-distance limits remain intact. Normal MPC costs and deceleration return immediately when configured TF is reached or lead acceleration ends.

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="daa447b525f016aeee93c17c61d30307307d36f77d18d57d379b9ccd62c8b6c3" semantic="d9b79ad7d398db26de208fd755fb6301820d04f30bb289b2c0ba80487aa2efe7" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** Disabled (`0`)
- **Range:** Disabled (`0`) ~ 5 Maximum follow (test) (`5`)
- **Step:** `1`
- **Options:** `0` Disabled, `1` 1 Weak, `2` 2 Mild, `3` 3 Brisk (recommended), `4` 4 Urgent follow, `5` 5 Maximum follow (test)
- **Menu:** Driving \> Cruise & Gap \> Follow Gap
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadAccelResponse -->

<!-- CARROT:MANUAL:BEGIN LeadAccelResponse -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END LeadAccelResponse -->

<!-- CARROT:SETTING:END LeadAccelResponse -->
