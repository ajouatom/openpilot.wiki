<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Gap 1 Lead Acceleration Response (0)

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## Gap 1 Lead Acceleration Response (0)

`LeadAccelResponse`

Sets how quickly the vehicle follows a lead that starts or accelerates while following-distance level 1 is selected. Levels 1–4 do not change the target gap. Test level 5 prioritizes TFollowGap1 and may release braking early with bounded extra acceleration as the lead pulls away.

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="f95e03fbe03e827d1d85206d2b5e401cab5eab31fec682e9aff53266e0bce0de" semantic="d0cad9869caa4ef9eed0278b7e95d148cb9b2022d10b8caeeef150dc0e681361" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** Disabled (`0`)
- **Range:** Disabled (`0`) ~ 5 Immediate (test) (`5`)
- **Step:** `1`
- **Options:** `0` Disabled, `1` 1 Quick, `2` 2 Agile, `3` 3 Assertive, `4` 4 Very agile, `5` 5 Immediate (test)
- **Menu:** Driving \> Cruise & Gap \> Follow Gap
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadAccelResponse -->

<!-- CARROT:MANUAL:BEGIN LeadAccelResponse -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END LeadAccelResponse -->

<!-- CARROT:SETTING:END LeadAccelResponse -->
