<!-- CARROT:GENERATED schema="1" locale="en" group="DISP_BRIGHT" param="ShowModelView" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Onroad Display Mode(C4)

**Menu:** Display \> Brightness & View

---

<!-- CARROT:SETTING:BEGIN ShowModelView -->
<a id="ShowModelView"></a>

## Onroad Display Mode(C4)

`ShowModelView`

Display mode when onroad screen brightness reaches the configured level 0: Show camera and model 1: Show camera only 2: Show model only 3: Hide camera and model

<!-- CARROT:AUTO:BEGIN ShowModelView -->
<!-- CARROT:AUTO:SOURCE facts="775e8bf7547d4ea102b5b77b649acd25e626c362ceaebd4993cba7e37401d591" semantic="d26368f707ba92997e6297acbb3e170d45ab8400aa18973add298ff964b310ff" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `3`
- **Step:** `1`
- **Menu:** Display \> Brightness & View
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ShowModelView -->

<!-- CARROT:MANUAL:BEGIN ShowModelView -->
<!-- CARROT:REVIEW reviewed-for="d26368f707ba92997e6297acbb3e170d45ab8400aa18973add298ff964b310ff" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The selected value changes behavior as follows.

- `0` — Show camera and model
- `1` — Show camera only
- `2` — Show model only
- `3` — Hide camera and model
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

After onroad brightness stabilizes, check camera/model visibility and glare.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END ShowModelView -->

<!-- CARROT:SETTING:END ShowModelView -->
