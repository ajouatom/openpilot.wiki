<!-- CARROT:GENERATED schema="1" locale="en" group="DISP_PATH" param="ShowPathModeLane" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Show Path Mode:LaneMode(11)

**Menu:** Display \> Path Display

---

<!-- CARROT:SETTING:BEGIN ShowPathModeLane -->
<a id="ShowPathModeLane"></a>

## Show Path Mode:LaneMode(11)

`ShowPathModeLane`

0: Standard 1–2, 5–6: Blocks 3–4, 7–8: Chevrons 9–11: Smooth chevrons 12: Smooth chevrons 2 13–15: Three, two or one line

<!-- CARROT:AUTO:BEGIN ShowPathModeLane -->
<!-- CARROT:AUTO:SOURCE facts="9c15b3caaab9ecb1bc20f745631a78e94973ee28e2dfdc96202dd83a8beb1336" semantic="825bc62982e0596dd6128150fad266f8102c23980863ddd7ed202e6848d91a65" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** `11`
- **Range:** `0` ~ `15`
- **Step:** `1`
- **Menu:** Display \> Path Display
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ShowPathModeLane -->

<!-- CARROT:MANUAL:BEGIN ShowPathModeLane -->
<!-- CARROT:REVIEW reviewed-for="84dcae423af30a9d71a99b3233ad4685a33a27d494e4c726b488130eb594905c" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

- `0` — Uses the stock path shape.
- `1`–`8` — Uses rectangle and chevron-style animated paths.
- `9`–`12` — Uses smooth chevron-style paths.
- `13`, `14`, `15` — Uses three-line, two-line, and one-line paths respectively.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Switch cruise and lane-mode states on the driving display and verify that path shape and color change as intended.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END ShowPathModeLane -->

<!-- CARROT:SETTING:END ShowPathModeLane -->
