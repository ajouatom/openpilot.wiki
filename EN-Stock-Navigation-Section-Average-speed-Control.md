<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_CAMERA" param="VehicleNaviSectionAvgControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Stock Navigation Section Average-speed Control

**Menu:** Driving \> Stock Navi (vNAVI) \> Camera, Section & School Zone

---

<!-- CARROT:SETTING:BEGIN VehicleNaviSectionAvgControl -->
<a id="VehicleNaviSectionAvgControl"></a>

## Stock Navigation Section Average-speed Control

`VehicleNaviSectionAvgControl`

Applies when external navigation is disconnected. The section limit multiplied by the safety factor is the target average speed. Time gained by driving below the target can automatically be used up to the cruise set speed. When the time runs out, the section cap applies again. Leaving the section resets the calculation. Cruise and accelerator inputs retain their normal behavior. Point-camera deceleration also applies at the start, intermediate and end cameras.

<!-- CARROT:AUTO:BEGIN VehicleNaviSectionAvgControl -->
<!-- CARROT:AUTO:SOURCE facts="2dfc3ec5bcecb625eb2149d3abfde05de2fa131c64dee4a3502b94221e8c9732" semantic="f92e02f1453bb5f67d0ed5bd91b502a028d80f4bf726eb3f6b635e25b42a445e" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Stock Navi (vNAVI) \> Camera, Section & School Zone
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviSectionAvgControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviSectionAvgControl -->
<!-- CARROT:REVIEW reviewed-for="f92e02f1453bb5f67d0ed5bd91b502a028d80f4bf726eb3f6b635e25b42a445e" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Applies when external navigation is disconnected. The section limit multiplied by the safety factor is the target average speed. Time gained by driving below the target can automatically be used up to the cruise set speed. When the time runs out, the section cap applies again. Leaving the section resets the calculation. Cruise and accelerator inputs retain their normal behavior. Point-camera deceleration also applies at the start, intermediate and end cameras.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Check the related parent setting and guidance state. After enabling, verify direction, distance and target speed; disable it if behavior differs from expectations.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Actual CAN reception and driving validation remain separate checks. [Reference](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviSectionAvgControl -->

<!-- CARROT:SETTING:END VehicleNaviSectionAvgControl -->
