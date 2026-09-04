<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Gap 1 Lead Acceleration Response (0)

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## Gap 1 Lead Acceleration Response (0)

`LeadAccelResponse`

Sets response to a lead starting or accelerating at following-distance level 1. When a stable radar lead remains but MPC changes to cruise, levels 3/4/5 may use up to 55/80/100% of the final CruiseMaxVals envelope. Levels 4–5 prioritize configured TFollowGap1 as the base target during positive lead acceleration. Normal control resumes immediately when lead acceleration or set-speed headroom ends.

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="0eefeaf8cf3d2a89f1e5c466662ba294c9afe3f8075c52788f340cf543632e4c" semantic="8048f0b6d8375c3d111badcb04c2807e115fdb067121ab62b6bc4ebb39a38950" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** Disabled (`0`)
- **Range:** Disabled (`0`) ~ 5 Acceleration tracking (test) (`5`)
- **Step:** `1`
- **Options:** `0` Disabled, `1` 1 Gentle, `2` 2 Smooth, `3` 3 Balanced (recommended), `4` 4 Strong gap control, `5` 5 Acceleration tracking (test)
- **Menu:** Driving \> Cruise & Gap \> Follow Gap
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadAccelResponse -->

<!-- CARROT:MANUAL:BEGIN LeadAccelResponse -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END LeadAccelResponse -->

<!-- CARROT:SETTING:END LeadAccelResponse -->
