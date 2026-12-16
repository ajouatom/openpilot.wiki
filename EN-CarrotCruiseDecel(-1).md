<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_CARROT" param="CarrotCruiseDecel" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# CarrotCruiseDecel(-1)

**Menu:** Driving \> Cruise & Gap \> Carrot Cruise

---

<!-- CARROT:SETTING:BEGIN CarrotCruiseDecel -->
<a id="CarrotCruiseDecel"></a>

## CarrotCruiseDecel(-1)

`CarrotCruiseDecel`

Carrot Cruise deceleration. -1: Cruise off

<!-- CARROT:AUTO:BEGIN CarrotCruiseDecel -->
<!-- CARROT:AUTO:SOURCE facts="878f2f8a73560e26f9a108a6b35c9ffe367e19092a80d76fce1d5eb81d614fb7" semantic="48bea43ad36b1bb1cc2a771296fefcaa768a2625eaa82005739b0c1d9d72f0f3" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `-1`
- **Range:** `-1` ~ `200`
- **Step:** `10`
- **Menu:** Driving \> Cruise & Gap \> Carrot Cruise
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotCruiseDecel -->

<!-- CARROT:MANUAL:BEGIN CarrotCruiseDecel -->
<!-- CARROT:REVIEW reviewed-for="ba7e233d65895feac8118c77053f75720240197ed3ffa0ecf87ea2f953e899d2" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Carrot Cruise Deceleration Setting.

- **Higher positive values:** Increase the maximum Carrot Cruise deceleration request.
- **Lower positive values:** Reduce the allowed deceleration request.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

On a supported vehicle and applicable drive mode, change one item at a time and check target speed and actual acceleration/deceleration requests.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> The current implementation applies only to supported Hyundai/Kia controllers. `-1` uses cruise disengagement instead of a Carrot Cruise deceleration request.
<!-- CARROT:NOTICE:END -->

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/cruise-gap.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CarrotCruiseDecel -->

<!-- CARROT:SETTING:END CarrotCruiseDecel -->
