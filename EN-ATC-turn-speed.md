<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_TBT" param="VehicleNaviAtcTurnSpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC turn speed

**Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcTurnSpeed -->
<a id="VehicleNaviAtcTurnSpeed"></a>

## ATC turn speed

`VehicleNaviAtcTurnSpeed`

(APN)0: not use, Turn Speed

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcTurnSpeed -->
<!-- CARROT:AUTO:SOURCE facts="87cb8c56da27a5d66ab3fd8486d6ec16deb59766cc2ea6be3a285d64459d4036" semantic="57eb983725480aec4a10f3c177f8a0945723bb9905cbdbbdfd08c671e37a68d9" review="current" -->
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
