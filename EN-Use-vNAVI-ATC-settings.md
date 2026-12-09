<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_SETTINGS" param="VehicleNaviAtcSeparateSettings" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Use vNAVI ATC settings

**Menu:** ATC · Auto Turn \> Stock Navi ATC \> ATC Settings Source

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcSeparateSettings -->
<a id="VehicleNaviAtcSeparateSettings"></a>

## Use vNAVI ATC settings

`VehicleNaviAtcSeparateSettings`

On uses the dedicated vNAVI values under TBT & ATC. Off follows the Carrot navigation ATC settings. Use vNAVI Route Driving to enable stock guidance.

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcSeparateSettings -->
<!-- CARROT:AUTO:SOURCE facts="d34f2f4faf46547a03b33c41ff6021eb3031edd2ee5a9fb340220570177c46d6" semantic="c01f523b5c5a9a93dec28b6031752d3b25edd0cdce0ea8ee56ff812fe5924779" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** ATC · Auto Turn \> Stock Navi ATC \> ATC Settings Source
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcSeparateSettings -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcSeparateSettings -->
<!-- CARROT:REVIEW reviewed-for="c01f523b5c5a9a93dec28b6031752d3b25edd0cdce0ea8ee56ff812fe5924779" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

On uses the dedicated vNAVI values under TBT & ATC. Off follows the Carrot navigation ATC settings. Use vNAVI Route Driving to enable stock guidance.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Check the related parent setting and guidance state. After enabling, verify direction, distance and target speed; disable it if behavior differs from expectations.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Actual CAN reception and driving validation remain separate checks. [Reference](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcSeparateSettings -->

<!-- CARROT:SETTING:END VehicleNaviAtcSeparateSettings -->
