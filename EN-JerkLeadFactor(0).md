<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_LEAD" param="JLeadFactor3" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# JerkLeadFactor(0)

**Menu:** Driving \> Cruise & Gap \> Lead Response

---

<!-- CARROT:SETTING:BEGIN JLeadFactor3 -->
<a id="JLeadFactor3"></a>

## JerkLeadFactor(0)

`JLeadFactor3`

Higher values respond more sensitively to acceleration changes of the lead vehicle

<!-- CARROT:AUTO:BEGIN JLeadFactor3 -->
<!-- CARROT:AUTO:SOURCE facts="04f8d67bea43af83469b0594cc7bf0944a8f6974f903fa56bcfa18137da3ceaf" semantic="d6ca8ecf22f471f3ee3bf31ac1f4bde19143eda8a40ac45e522e839c0fa4a847" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0`
- **Range:** `0` ~ `100`
- **Step:** `10`
- **Menu:** Driving \> Cruise & Gap \> Lead Response
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END JLeadFactor3 -->

<!-- CARROT:MANUAL:BEGIN JLeadFactor3 -->
<!-- CARROT:REVIEW reviewed-for="d6ca8ecf22f471f3ee3bf31ac1f4bde19143eda8a40ac45e522e839c0fa4a847" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Higher values respond more sensitively to acceleration changes of the lead vehicle.

- **Higher:** Responds more strongly to changes in lead-vehicle acceleration.
- **Lower:** Reduces the influence of that change rate.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Compare response onset and ride comfort under the same lead-vehicle acceleration or deceleration condition.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/cruise-gap.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END JLeadFactor3 -->

<!-- CARROT:SETTING:END JLeadFactor3 -->
