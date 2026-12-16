<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_TBT" param="VehicleNaviAtcTurnEnd" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC speed-control time distance

**Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcTurnEnd -->
<a id="VehicleNaviAtcTurnEnd"></a>

## ATC speed-control time distance

`VehicleNaviAtcTurnEnd`

Braking completion distance equals speed × time.

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcTurnEnd -->
<!-- CARROT:AUTO:SOURCE facts="d4be4fe7dc52661a48800179696d951d16d60103f243f9784deda3b00290b896" semantic="f57bda380fefe508ecae64ee71977dda9a2f04abd436fcf2f4f29f08af53c406" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `6`
- **Range:** `0` ~ `30`
- **Step:** `1`
- **Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcTurnEnd -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcTurnEnd -->
<!-- CARROT:REVIEW reviewed-for="f89d0e30a1a4cc50918448fc738c5aeb4fd663adc5060e25a1416b829629c3bb" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Sets the ATC deceleration completion margin as speed multiplied by time. Higher values request reaching the target earlier; lower values complete closer to the turn.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Applies when vNAVI Route Driving and dedicated vNAVI settings are enabled. Otherwise the shared Carrot ATC values apply. Verify the displayed instruction and behavior after changes.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Actual CAN reception and driving validation remain separate checks. [Reference](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcTurnEnd -->

<!-- CARROT:SETTING:END VehicleNaviAtcTurnEnd -->
