<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Gap 1 Lead Acceleration Response (0)

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## Gap 1 Lead Acceleration Response (0)

`LeadAccelResponse`

Sets how quickly the vehicle follows a lead that starts or accelerates while following-distance level 1 is selected. It applies equally in every drive mode and does not change braking response or the target gap. Level 5 is an intentionally forceful test setting.

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="df7f46a53c46d8bda876bd2e1a240c4b38d91d4443d24f1436b02f60d2d6d7de" semantic="dedc61527059f3f722cb7c5d8440cd077156be504ab88ed7b2223180b655250f" review="needs_review" -->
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
