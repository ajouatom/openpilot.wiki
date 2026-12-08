<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_TBT" param="VehicleNaviRouteDrive" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# vNAVI Route Driving

**Menu:** Driving \> Stock Navi (vNAVI) \> TBT & ATC

---

<!-- CARROT:SETTING:BEGIN VehicleNaviRouteDrive -->
<a id="VehicleNaviRouteDrive"></a>

## vNAVI Route Driving

`VehicleNaviRouteDrive`

Use compatible stock TBT for ATC and a local route synthesized from map roads. Off by default; external navigation takes priority. Hyundai/Kia CAN-FD accepts valid 24-byte TBT without a model whitelist; absent or incompatible data leaves it inactive. This does not recover the entire stock route.

<!-- CARROT:AUTO:BEGIN VehicleNaviRouteDrive -->
<!-- CARROT:AUTO:SOURCE facts="ba39d2cf7b8b0068c355d036b4bf5df616d28698451806e9c4fbc9b5d6e90a71" semantic="89e87d7476b94325502d2c4a58874de5de23cff6022c44197c5b36fec812e9e1" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Stock Navi (vNAVI) \> TBT & ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviRouteDrive -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviRouteDrive -->
<!-- CARROT:REVIEW reviewed-for="89e87d7476b94325502d2c4a58874de5de23cff6022c44197c5b36fec812e9e1" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Use compatible stock TBT for ATC and a local route synthesized from map roads. Off by default; external navigation takes priority. Hyundai/Kia CAN-FD accepts valid 24-byte TBT without a model whitelist; absent or incompatible data leaves it inactive. This does not recover the entire stock route.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Check the related parent setting and guidance state. After enabling, verify direction, distance and target speed; disable it if behavior differs from expectations.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Actual CAN reception and driving validation remain separate checks. [Reference](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/lane-change.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviRouteDrive -->

<!-- CARROT:SETTING:END VehicleNaviRouteDrive -->
