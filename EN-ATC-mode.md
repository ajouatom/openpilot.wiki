<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_TBT" param="VehicleNaviAtcMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC mode

**Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcMode -->
<a id="VehicleNaviAtcMode"></a>

## ATC mode

`VehicleNaviAtcMode`

0: off, 1: lane change/turn, 2: lane change/turn + speed, 3: speed. Set the right lane-change distance in details. Zero metres disables it. The add-on operates with mode 1 or 2.

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcMode -->
<!-- CARROT:AUTO:SOURCE facts="af9a2a8a6ddb94465befd9c50b56573df0ffd4dafcc69eea75e89d2a4e35a230" semantic="a3105cd4cb4a10cceb09c3b58188ae6caae49c33a47a277bfc79bdf0a8ec1199" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `3`
- **Step:** `1`
- **Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcMode -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcMode -->
<!-- CARROT:REVIEW reviewed-for="a3105cd4cb4a10cceb09c3b58188ae6caae49c33a47a277bfc79bdf0a8ec1199" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

0: off, 1: lane change/turn, 2: lane change/turn + speed, 3: speed. Set the right lane-change distance in details. Zero metres disables it. The add-on operates with mode 1 or 2.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Applies when vNAVI Route Driving and dedicated vNAVI settings are enabled. Otherwise the shared Carrot ATC values apply. Verify the displayed instruction and behavior after changes.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Actual CAN reception and driving validation remain separate checks. [Reference](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcMode -->

<!-- CARROT:SETTING:END VehicleNaviAtcMode -->
