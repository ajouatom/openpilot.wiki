<!-- CARROT:GENERATED schema="1" locale="en" group="DISP_BRIGHT" param="CarrotUiRenderer" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Onroad Graphics(0)

**Menu:** Display \> Brightness & View

---

<!-- CARROT:SETTING:BEGIN CarrotUiRenderer -->
<a id="CarrotUiRenderer"></a>

## Onroad Graphics(0)

`CarrotUiRenderer`

0: Legacy (default) 1: Modern (experimental) Reboot to apply. Falls back to Legacy if Modern cannot start.

<!-- CARROT:AUTO:BEGIN CarrotUiRenderer -->
<!-- CARROT:AUTO:SOURCE facts="ab615ec4e3381eae4d5c95c0fcbf280036ec9109fd6d34feecdd78b3a324dcb8" semantic="ac1a6324f1da8bf95fe5a2640caf61d06fa94a4e2e5a65a3721b3ed2bfa4f743" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** 0 Legacy (`0`)
- **Range:** 0 Legacy (`0`) ~ 1 Modern (`1`)
- **Step:** `1`
- **Options:** `0` 0 Legacy, `1` 1 Modern
- **Menu:** Display \> Brightness & View
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotUiRenderer -->

<!-- CARROT:MANUAL:BEGIN CarrotUiRenderer -->
<!-- CARROT:REVIEW reviewed-for="ac1a6324f1da8bf95fe5a2640caf61d06fa94a4e2e5a65a3721b3ed2bfa4f743" reviewed-at="2026-12-26T05:51:12Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

`0` keeps the existing driving view. `1` selects Modern with a new layout for speed, lead distance, lane lines, turn guidance and alerts. Home and Settings stay the same.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Save while parked and reboot. Check the display, alerts and touch response. To return to Legacy, save `0` and reboot.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Modern is experimental. The UI falls back to Legacy if Modern cannot start. The web interface is selected separately.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CarrotUiRenderer -->

<!-- CARROT:SETTING:END CarrotUiRenderer -->
