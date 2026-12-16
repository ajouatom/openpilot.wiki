<!-- CARROT:GENERATED schema="1" locale="en" group="DISP_PATH" param="ShowPathColorCruiseOff" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Show Path Color:CruiseOFF(1)

**Menu:** Display \> Path Display

---

<!-- CARROT:SETTING:BEGIN ShowPathColorCruiseOff -->
<a id="ShowPathColorCruiseOff"></a>

## Show Path Color:CruiseOFF(1)

`ShowPathColorCruiseOff`

0–4: Red, orange, yellow, green, blue 5–9: Navy, violet, brown, white, black 10–19: Same colors with outline

<!-- CARROT:AUTO:BEGIN ShowPathColorCruiseOff -->
<!-- CARROT:AUTO:SOURCE facts="8bf6f0e07abda3885cbdd75d9f6070d91e723c3c6ea4ef338276f210dd26a66f" semantic="37ea33febf5f02da00603b8c8b98f9bcefe44b82c569ba43d3439b8cc07c9fc4" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** `1`
- **Range:** `0` ~ `19`
- **Step:** `1`
- **Menu:** Display \> Path Display
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ShowPathColorCruiseOff -->

<!-- CARROT:MANUAL:BEGIN ShowPathColorCruiseOff -->
<!-- CARROT:REVIEW reviewed-for="a49ee2ac59951411b6a5ff92f21e37706f20d0ab78df06c01f21fdaff8b23119" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

`0`–`9` select red, orange, yellow, green, blue, navy, violet, brown, white, and black for the cruise-off path. `10`–`19` add an emphasis outline to the matching color.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Switch cruise and lane-mode states on the driving display and verify that path shape and color change as intended.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END ShowPathColorCruiseOff -->

<!-- CARROT:SETTING:END ShowPathColorCruiseOff -->
