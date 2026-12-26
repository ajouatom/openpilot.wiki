<!-- CARROT:GENERATED schema="1" locale="en" group="DISP_BRIGHT" param="CarrotUiRenderer" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Onroad Graphics(1)

**Menu:** Display \> Brightness & View

---

<!-- CARROT:SETTING:BEGIN CarrotUiRenderer -->
<a id="CarrotUiRenderer"></a>

## Onroad Graphics(1)

`CarrotUiRenderer`

Choose the driving view. 0: Legacy (recovery) 1: Modern (default) Reboot to apply. Falls back to Legacy if Modern cannot start.

<!-- CARROT:AUTO:BEGIN CarrotUiRenderer -->
<!-- CARROT:AUTO:SOURCE facts="f422b0f751cc7a5a417032bb857b1395759b5be088e9514f4ca3bd23499b0afd" semantic="8558d7cb9faf9d8c8d6e9d7ca9111a077df87149d2d886ed0fbedb705db61056" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** 1 Modern (`1`)
- **Range:** 0 Legacy (`0`) ~ 1 Modern (`1`)
- **Step:** `1`
- **Options:** `0` 0 Legacy, `1` 1 Modern
- **Menu:** Display \> Brightness & View
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotUiRenderer -->

<!-- CARROT:MANUAL:BEGIN CarrotUiRenderer -->
<!-- CARROT:REVIEW reviewed-for="8558d7cb9faf9d8c8d6e9d7ca9111a077df87149d2d886ed0fbedb705db61056" reviewed-at="2026-12-26T07:55:10Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

`0` keeps the existing driving view. `1` selects Modern with a new layout for speed, lead distance, lane lines, turn guidance and alerts. Home and Settings stay the same.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Save while parked and reboot. Check the display, alerts and touch response. To return to Legacy, save `0` and reboot. The first boot with this update switches both the web interface and driving view to Modern once. Later updates preserve each selection.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

The UI falls back to Legacy if Modern cannot start. The web interface is selected separately.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CarrotUiRenderer -->

<!-- CARROT:SETTING:END CarrotUiRenderer -->
