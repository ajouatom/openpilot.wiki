<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_TBT" param="VehicleNaviAtcPreLaneChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# vNAVI ATC pre-lane move before forks

**Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcPreLaneChange -->
<a id="VehicleNaviAtcPreLaneChange"></a>

## vNAVI ATC pre-lane move before forks

`VehicleNaviAtcPreLaneChange`

Off by default. Moves one lane at a time toward a freeway fork within 2 km. City turn preparation is limited to 500 m and requires verified current/total lane data (currently EV4). Also enables automatic left ATC lane changes. Both sides require fresh vehicle/lane inputs, a known dashed boundary, front clearance, rear-side information and sustained confirmation; missing information prevents a start.

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcPreLaneChange -->
<!-- CARROT:AUTO:SOURCE facts="3e7f395563c418dcb101d093ae8708f9f96e3f31f53acfc028e9333fce35c542" semantic="d13f8b9c981798b57e5011696ef5e0310aaa88bad5b228968fad8f708a2bfd00" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** ATC · Auto Turn \> Stock Navi ATC \> TBT & ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcPreLaneChange -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcPreLaneChange -->
<!-- CARROT:REVIEW reviewed-for="d13f8b9c981798b57e5011696ef5e0310aaa88bad5b228968fad8f708a2bfd00" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Moves one lane at a time toward a freeway fork within 2 km. City turn preparation is limited to 500 m and requires verified current/total lane data (currently EV4). Also enables automatic left ATC lane changes. Both sides require fresh vehicle/lane inputs, a known dashed boundary, front clearance, rear-side information and sustained confirmation; missing information prevents a start.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Applies when vNAVI Route Driving and dedicated vNAVI settings are enabled. Otherwise the shared Carrot ATC values apply. Verify the displayed instruction and behavior after changes.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Actual CAN reception and driving validation remain separate checks. [Reference](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/lane-change.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcPreLaneChange -->

<!-- CARROT:SETTING:END VehicleNaviAtcPreLaneChange -->
