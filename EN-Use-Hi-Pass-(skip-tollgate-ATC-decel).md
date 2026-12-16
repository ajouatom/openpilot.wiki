<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_TBT" param="UseHiPass" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Use Hi-Pass (skip tollgate ATC decel)

**Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC

---

<!-- CARROT:SETTING:BEGIN UseHiPass -->
<a id="UseHiPass"></a>

## Use Hi-Pass (skip tollgate ATC decel)

`UseHiPass`

Off: Slow to the toll gate speed limit On: Skip forced ATC slowing at toll gates

<!-- CARROT:AUTO:BEGIN UseHiPass -->
<!-- CARROT:AUTO:SOURCE facts="c6307739959742deffc694fe955bf7d7b373c915d2af6b9892560761a74ab214" semantic="87708445bab790f479eff085b1229087ba490fc6ff912867589fe25a11e94e2f" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC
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
