<!-- CARROT:GENERATED schema="1" locale="en" group="ATC_GENERAL" param="AutoTurnMapChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC Helper Map display(0)

**Menu:** ATC · Auto Turn \> General ATC

---

<!-- CARROT:SETTING:BEGIN AutoTurnMapChange -->
<a id="AutoTurnMapChange"></a>

## ATC Helper Map display(0)

`AutoTurnMapChange`

Switch to the map automatically during ATC.

<!-- CARROT:AUTO:BEGIN AutoTurnMapChange -->
<!-- CARROT:AUTO:SOURCE facts="fbb7aaaf5a3949571c03f1b891539ac4e16dfb700b661d727cdadcb3d34093cd" semantic="f1041068c715faeecdca6c95a58d0b4e590c0eeeb6caa32b2b54ec8376b4ede4" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** ATC · Auto Turn \> General ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoTurnMapChange -->

<!-- CARROT:MANUAL:BEGIN AutoTurnMapChange -->
<!-- CARROT:REVIEW reviewed-for="e5a6acf262e3326cb0dab44709ee7c0a63122f628c93714fdb9143510beeead6" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

- **On:** Switches the connected display to map mode when ATC turn control activates, then returns to the road view after the section.
- **Off:** ATC does not send display-switch commands.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Test where lane markings are clear and nearby traffic is absent, checking the wait, lane validation, and completion timing after signaling.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="NOTE" -->
> [!NOTE]
> This helper switches to the connected external navigation map while ATC is active.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoTurnMapChange -->

<!-- CARROT:SETTING:END AutoTurnMapChange -->
