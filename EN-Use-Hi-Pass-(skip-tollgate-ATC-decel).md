<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_TBT" param="UseHiPass" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Use Hi-Pass (skip tollgate ATC decel)

**Menu:** Driving \> Stock Navi (vNAVI) \> TBT & ATC

---

<!-- CARROT:SETTING:BEGIN UseHiPass -->
<a id="UseHiPass"></a>

## Use Hi-Pass (skip tollgate ATC decel)

`UseHiPass`

When enabled, disables ATC deceleration at tollgates so speed is left to lead following, curve control, and the driver. When off, uses the existing road-limit tollgate deceleration.

<!-- CARROT:AUTO:BEGIN UseHiPass -->
<!-- CARROT:AUTO:SOURCE facts="7379a36b18a3bc0467c17ae49fcacff9ee2757ecf0473a755536091c355b3e6b" semantic="d6396051cb9020c58643cea6ed2af5e883c017ac7e919048685b30f3d0b0e8a6" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Stock Navi (vNAVI) \> TBT & ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END UseHiPass -->

<!-- CARROT:MANUAL:BEGIN UseHiPass -->
<!-- CARROT:REVIEW reviewed-for="d6396051cb9020c58643cea6ed2af5e883c017ac7e919048685b30f3d0b0e8a6" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

When enabled, disables ATC deceleration at tollgates so speed is left to lead following, curve control, and the driver. When off, uses the existing road-limit tollgate deceleration.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Check the related parent setting and guidance state. After enabling, verify direction, distance and target speed; disable it if behavior differs from expectations.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Actual CAN reception and driving validation remain separate checks. [Reference](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END UseHiPass -->

<!-- CARROT:SETTING:END UseHiPass -->
