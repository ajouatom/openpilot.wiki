<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Lead Acceleration Response (0)

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## Lead Acceleration Response (0)

`LeadAccelResponse`

Sets the driver’s preferred MPC response to a lead starting or accelerating at every following-distance level. It uses the selected gap’s TF; response levels 4–5 prioritize that gap’s TFollowGap setting during positive lead acceleration. Active aChangeCost by level is 170/130/80/36/10 and the additional multiplier on existing jerk cost is 95/80/60/35/15%. Levels 1–2 are mild, level 3 is brisk for everyday use, level 4 is urgent follow, and level 5 is maximum test follow. With a stable radar lead, levels 3/4/5 also operate when MPC source is cruise. No acceleration is added after MPC; CruiseMaxVals, curve, cut-in, and danger-distance limits remain intact. Normal MPC costs and deceleration return immediately when configured TF is reached or lead acceleration ends. During lane-change starting and finishing, this response boost and the level 4–5 TF exception are disabled, retaining normal base spacing.

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="4afe6b2e64210fc774a2bfb8a6b89c8a42f0bfc74118dd3aca653c2c1c4b6d26" semantic="25482ccb4a27e4afd689397ead6f7cb8fbdc8fd67e0b6313e9acc12b57916f80" review="current" -->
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
<!-- CARROT:REVIEW reviewed-for="25482ccb4a27e4afd689397ead6f7cb8fbdc8fd67e0b6313e9acc12b57916f80" reviewed-at="2026-09-08T22:51:07.209617+00:00" -->
<!-- CARROT:MANUAL:END LeadAccelResponse -->

<!-- CARROT:SETTING:END LeadAccelResponse -->
