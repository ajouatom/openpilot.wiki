<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_TBT" param="VehicleNaviAtcHighwaySpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# vNAVI ATC motorway/expressway speed

**Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcHighwaySpeed -->
<a id="VehicleNaviAtcHighwaySpeed"></a>

## vNAVI ATC motorway/expressway speed

`VehicleNaviAtcHighwaySpeed`

Sets the ATC turn and fork target on confirmed motorways and expressways. Zero uses the existing speed behavior.

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcHighwaySpeed -->
<!-- CARROT:AUTO:SOURCE facts="a0c26121414751e503d0a79620154d2870457124e68b8ff0926827c899a44a16" semantic="ecf917dc8b785c71270d8fd2076707ec3705c1e74c2c8cda7a4e9e6b5fb20cc0" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0km/h`
- **Range:** `0km/h` ~ `120km/h`
- **Step:** `5`
- **Display unit:** `km/h`
- **Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcHighwaySpeed -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcHighwaySpeed -->
<!-- CARROT:REVIEW reviewed-for="ecf917dc8b785c71270d8fd2076707ec3705c1e74c2c8cda7a4e9e6b5fb20cc0" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Sets the ATC turn and fork target on confirmed motorways and expressways. Zero uses the existing speed behavior.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Applies when vNAVI Route Driving and dedicated vNAVI settings are enabled. Otherwise the shared Carrot ATC values apply. Verify the displayed instruction and behavior after changes.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Actual CAN reception and driving validation remain separate checks. [Reference](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcHighwaySpeed -->

<!-- CARROT:SETTING:END VehicleNaviAtcHighwaySpeed -->
