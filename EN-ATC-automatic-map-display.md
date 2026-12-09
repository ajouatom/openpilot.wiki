<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_TBT" param="VehicleNaviAtcMapChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC automatic map display

**Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcMapChange -->
<a id="VehicleNaviAtcMapChange"></a>

## ATC automatic map display

`VehicleNaviAtcMapChange`

(APN) Turn On Map When ATC

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcMapChange -->
<!-- CARROT:AUTO:SOURCE facts="0df4f1b12edcc5498f436d51dc42a7bf386b5a160c53ecb01943c9054dfaccc2" semantic="32820db617dd772645bc3efd3816db50b157350fd7a06db7d4aa3b38f4736e4e" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcMapChange -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcMapChange -->
<!-- CARROT:REVIEW reviewed-for="32820db617dd772645bc3efd3816db50b157350fd7a06db7d4aa3b38f4736e4e" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

When enabled, requests a map display change during ATC guidance. Off leaves that automatic display change disabled; this setting does not enable steering or deceleration.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Applies when vNAVI Route Driving and dedicated vNAVI settings are enabled. Otherwise the shared Carrot ATC values apply. Verify the displayed instruction and behavior after changes.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Actual CAN reception and driving validation remain separate checks. [Reference](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcMapChange -->

<!-- CARROT:SETTING:END VehicleNaviAtcMapChange -->
