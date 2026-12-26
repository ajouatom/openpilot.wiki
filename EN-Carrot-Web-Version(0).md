<!-- CARROT:GENERATED schema="1" locale="en" group="DISP_BRIGHT" param="CarrotWebMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Carrot Web Version(0)

**Menu:** Display \> Brightness & View

---

<!-- CARROT:SETTING:BEGIN CarrotWebMode -->
<a id="CarrotWebMode"></a>

## Carrot Web Version(0)

`CarrotWebMode`

0: Legacy (default) 1: Modern (experimental) Reboot and reopen the same address. AR overlays and external terminal support require Legacy.

<!-- CARROT:AUTO:BEGIN CarrotWebMode -->
<!-- CARROT:AUTO:SOURCE facts="5e88e689e034c4ff3bc2d595579920b713f9754d25ccce148e8a57d0b12c31b9" semantic="1e6d798e4d495a1dc86f98e8673090af8c6fb63a686191d8196347b2e7a47b58" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** 0 Legacy (`0`)
- **Range:** 0 Legacy (`0`) ~ 1 Modern (`1`)
- **Step:** `1`
- **Options:** `0` 0 Legacy, `1` 1 Modern
- **Menu:** Display \> Brightness & View
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotWebMode -->

<!-- CARROT:MANUAL:BEGIN CarrotWebMode -->
<!-- CARROT:REVIEW reviewed-for="1e6d798e4d495a1dc86f98e8673090af8c6fb63a686191d8196347b2e7a47b58" reviewed-at="2026-12-26T05:51:12Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

`0` keeps Legacy Carrot Web. `1` runs Modern on the standard external web service of comma 3, 3X and 4. The driving display is selected separately.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Save while parked and reboot. On the same private network, connect to the current device IP on port 7000. To return to Legacy, save `0` and reboot.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Use Legacy for AR overlays and external remote terminal support. The existing recovery service stays on port 6999.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CarrotWebMode -->

<!-- CARROT:SETTING:END CarrotWebMode -->
