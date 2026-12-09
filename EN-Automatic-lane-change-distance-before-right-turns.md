<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_TBT" param="VehicleNaviAtcRightLaneChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Automatic lane-change distance before right turns

**Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcRightLaneChange -->
<a id="VehicleNaviAtcRightLaneChange"></a>

## Automatic lane-change distance before right turns

`VehicleNaviAtcRightLaneChange`

Zero metres disables this feature. The selected distance applies on confirmed highways, capped at 500m otherwise. Existing ATC lane-change conditions apply.

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcRightLaneChange -->
<!-- CARROT:AUTO:SOURCE facts="97196534ec796c570deb3b28b653909acd43437c075f9db4add5c731c7fea382" semantic="435e5e28e5fb045828d6c77be2cd1115e5a5ca99734fce80b19f33000354fc04" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0m`
- **Range:** `0m` ~ `2000m`
- **Step:** `50`
- **Display unit:** `m`
- **Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcRightLaneChange -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcRightLaneChange -->
<!-- CARROT:REVIEW reviewed-for="435e5e28e5fb045828d6c77be2cd1115e5a5ca99734fce80b19f33000354fc04" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Zero metres disables this feature. The selected distance applies on confirmed highways, capped at 500m otherwise. Existing ATC lane-change conditions apply.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Applies when vNAVI Route Driving and dedicated vNAVI settings are enabled. Otherwise the shared Carrot ATC values apply. Verify the displayed instruction and behavior after changes.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Actual CAN reception and driving validation remain separate checks. [Reference](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcRightLaneChange -->

<!-- CARROT:SETTING:END VehicleNaviAtcRightLaneChange -->
