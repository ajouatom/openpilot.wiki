<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_TBT" param="VehicleNaviAtcHighwaySpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# vNAVI ATC motorway/expressway speed

**Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcHighwaySpeed -->
<a id="VehicleNaviAtcHighwaySpeed"></a>

## vNAVI ATC motorway/expressway speed

`VehicleNaviAtcHighwaySpeed`

Turn and fork speed on motorways and expressways. 0: Use regular turn speed

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcHighwaySpeed -->
<!-- CARROT:AUTO:SOURCE facts="04882ba31bda96ce32febc5b068cadd4507adf07c40e860f596385e1494e5fed" semantic="19e25737b4a157711c33243e83328d8b50c94c2874bee060dea58347af988956" review="needs_review" -->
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
