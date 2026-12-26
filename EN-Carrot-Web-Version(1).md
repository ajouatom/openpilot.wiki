<!-- CARROT:GENERATED schema="1" locale="en" group="DISP_BRIGHT" param="CarrotWebMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Carrot Web Version(1)

**Menu:** Display \> Brightness & View

---

<!-- CARROT:SETTING:BEGIN CarrotWebMode -->
<a id="CarrotWebMode"></a>

## Carrot Web Version(1)

`CarrotWebMode`

Choose the web interface. 0: Legacy (recovery) 1: Modern (default) Reboot and reopen the same address. AR overlays and external terminal support require Legacy.

<!-- CARROT:AUTO:BEGIN CarrotWebMode -->
<!-- CARROT:AUTO:SOURCE facts="e275b89d21fe32d6b5274e8c008406832642bf97b3d76701046b0e487e9185d2" semantic="80f621314df77d178fcfd8901a9944f3adb8027cf5b8a68e09e5a6786e40a278" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** 1 Modern (`1`)
- **Range:** 0 Legacy (`0`) ~ 1 Modern (`1`)
- **Step:** `1`
- **Options:** `0` 0 Legacy, `1` 1 Modern
- **Menu:** Display \> Brightness & View
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotWebMode -->

<!-- CARROT:MANUAL:BEGIN CarrotWebMode -->
<!-- CARROT:REVIEW reviewed-for="80f621314df77d178fcfd8901a9944f3adb8027cf5b8a68e09e5a6786e40a278" reviewed-at="2026-12-26T07:55:10Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

`0` keeps Legacy Carrot Web. `1` runs Modern on the standard external web service of comma 3, 3X and 4. The driving display is selected separately.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Save while parked and reboot. On the same private network, connect to the current device IP on port 7000. To return to Legacy, save `0` and reboot. The first boot with this update switches both the web interface and driving view to Modern once. Later updates preserve each selection.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Use Legacy for AR overlays and external remote terminal support. The existing recovery service stays on port 6999.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CarrotWebMode -->

<!-- CARROT:SETTING:END CarrotWebMode -->
