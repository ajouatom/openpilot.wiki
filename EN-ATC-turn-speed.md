<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_TBT" param="VehicleNaviAtcTurnSpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC turn speed

**Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcTurnSpeed -->
<a id="VehicleNaviAtcTurnSpeed"></a>

## ATC turn speed

`VehicleNaviAtcTurnSpeed`

Target speed during a turn. 0: Off

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcTurnSpeed -->
<!-- CARROT:AUTO:SOURCE facts="951e59e6d820b6489d29acc38df19be631d28a0baf1b4f16209b65c78879f5ac" semantic="d1f1bac7c9ea51d0d1e57b6891e5330fcb0b701c4a3c283f52cd7261b19daba6" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `20km/h`
- **Range:** `0km/h` ~ `100km/h`
- **Step:** `5`
- **Display unit:** `km/h`
- **Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcTurnSpeed -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcTurnSpeed -->
<!-- CARROT:REVIEW reviewed-for="57eb983725480aec4a10f3c177f8a0945723bb9905cbdbbdfd08c671e37a68d9" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Sets the turn target speed. Higher values request faster turns; lower values request slower turns. Zero disables this speed setting.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Applies when vNAVI Route Driving and dedicated vNAVI settings are enabled. Otherwise the shared Carrot ATC values apply. Verify the displayed instruction and behavior after changes.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Actual CAN reception and driving validation remain separate checks. [Reference](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcTurnSpeed -->

<!-- CARROT:SETTING:END VehicleNaviAtcTurnSpeed -->
