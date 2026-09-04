<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Gap 1 Lead Acceleration Response (0)

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## Gap 1 Lead Acceleration Response (0)

`LeadAccelResponse`

Sets response to a lead starting or accelerating at following-distance level 1. Levels 1–2 are weak or mild and level 3 is the brisk everyday choice. When a stable radar lead remains but MPC changes to cruise, levels 3/4/5 use opening distance and relative speed and may use up to 65/95/100% of the final CruiseMaxVals envelope. Level 4 urgently recovers toward TFollowGap1 and level 5 is maximum-response test mode. Normal control resumes immediately when lead acceleration or set-speed headroom ends.

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="0c36ae64c2e2ee4193a9db706570d23c27059ae1dac4f4da8308b1903f8f1d6f" semantic="606d4cd579f9405ea3fa8e3a15b1c7c4b609b87482265d15630d6e28a451fb5e" review="needs_review" -->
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
