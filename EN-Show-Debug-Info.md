<!-- CARROT:GENERATED schema="1" locale="en" group="DISP_SCREEN" param="ShowDebugUI" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Show Debug Info

**Menu:** Display \> On-screen Info

---

<!-- CARROT:SETTING:BEGIN ShowDebugUI -->
<a id="ShowDebugUI"></a>

## Show Debug Info

`ShowDebugUI`

0: Hide 1–2: Show debug information

<!-- CARROT:AUTO:BEGIN ShowDebugUI -->
<!-- CARROT:AUTO:SOURCE facts="7db87b6516683fd0ca53192bffcce32df4b17fac1f74361fddeaa33b04912cbe" semantic="7e044c864c08b7504e1bc53a50b893a40f0cc220de7ae9bffaaa917446a26198" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `1`
- **Range:** `0` ~ `2`
- **Step:** `1`
- **Menu:** Display \> On-screen Info
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ShowDebugUI -->

<!-- CARROT:MANUAL:BEGIN ShowDebugUI -->
<!-- CARROT:REVIEW reviewed-for="5427f7c6ad263c8644a81441bc61043f741eccdf5c7938a34fb92f7a0320090d" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

- `0` — Hides debug information.
- `1`, `2` — In the current implementation, both show debug information on the driving display.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Check placement and readability on the driving display and enable only the information you need.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END ShowDebugUI -->

<!-- CARROT:SETTING:END ShowDebugUI -->
