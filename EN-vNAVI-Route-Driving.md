<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_TBT" param="VehicleNaviRouteDrive" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# vNAVI Route Driving

**Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC

---

<!-- CARROT:SETTING:BEGIN VehicleNaviRouteDrive -->
<a id="VehicleNaviRouteDrive"></a>

## vNAVI Route Driving

`VehicleNaviRouteDrive`

Use compatible stock guidance for ATC and a local route synthesized from map roads. Off by default; external navigation takes priority. Hyundai/Kia CAN-FD prioritizes valid 24-byte TBT; cars without TBT can also use clear left/right turns on a selected ADASIS route. Unguided predicted paths are excluded; recalculation, cancellation and expired reception discard candidates. Support depends on protocol rather than model name. This does not recover the entire stock route.

<!-- CARROT:AUTO:BEGIN VehicleNaviRouteDrive -->
<!-- CARROT:AUTO:SOURCE facts="72a4c4de91725d5e56f9521f42904cbcba796092cae96129086ef24dc85f06b9" semantic="844f395cf7d1e1c335bb192a3648a1fdffe0241a9a5980cda588e11eeb4798c9" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviRouteDrive -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviRouteDrive -->
<!-- CARROT:REVIEW reviewed-for="844f395cf7d1e1c335bb192a3648a1fdffe0241a9a5980cda588e11eeb4798c9" reviewed-at="2026-12-09T12:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

On connects stock guidance to existing ATC; off excludes this input. Connected external navigation and external destination guidance take priority.

Valid 24-byte TBT has priority. Cars without TBT can use clear left/right turns on an active selected route carried by the same ADASIS protocol. Unguided predicted paths are excluded; recalculation, cancellation and expired reception discard candidates.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Check the related parent setting and guidance state. After enabling, verify direction, distance and target speed; disable it if behavior differs from expectations.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

ADASIS fallback covers 45–135-degree turns on ordinary roads; it does not infer shallow forks, U-turns, compound junctions or roundabouts. New candidates wait one second and remain active for at most 35 m / 8 s after passing. Losing an explicit TBT stream does not switch to this fallback.

This does not recover the entire stock route and retains existing ATC steering/lane-change conditions. Actual CAN reception and road validation are separate checks. [Guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/lane-change.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviRouteDrive -->

<!-- CARROT:SETTING:END VehicleNaviRouteDrive -->
