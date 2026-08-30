<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_LEAD" param="LeadResponseMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Lead Response Mode(0)

**Menu:** Driving \> Cruise & Gap \> Lead Response

---

<!-- CARROT:SETTING:BEGIN LeadResponseMode -->
<a id="LeadResponseMode"></a>

## Lead Response Mode(0)

`LeadResponseMode`

0: Smooth uses surplus distance for an early gentle response. 1: Balanced. 2: Sync follows lead acceleration more directly. All modes blend toward the safety response when the margin is small.

<!-- CARROT:AUTO:BEGIN LeadResponseMode -->
<!-- CARROT:AUTO:SOURCE facts="6f6a2e68b846cc640409fcc3f3a862498e4d9a1d4cbc7fdb0ed54177139156c5" semantic="2431d5548070f4f4b76d0f06fecd4153db44c5999e21990fb6510aa0f5d532b0" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** Smooth (`0`)
- **Range:** Smooth (`0`) ~ Sync (`2`)
- **Step:** `1`
- **Options:** `0` Smooth, `1` Balanced, `2` Sync
- **Menu:** Driving \> Cruise & Gap \> Lead Response
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadResponseMode -->

<!-- CARROT:MANUAL:BEGIN LeadResponseMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END LeadResponseMode -->

<!-- CARROT:SETTING:END LeadResponseMode -->
