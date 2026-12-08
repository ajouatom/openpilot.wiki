<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_LANECHANGE" param="AtcPreLaneChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC pre-lane move before forks(0)

**Menu:** Driving \> Steering \> Lane Change (Auto Turn)

---

<!-- CARROT:SETTING:BEGIN AtcPreLaneChange -->
<a id="AtcPreLaneChange"></a>

## ATC pre-lane move before forks(0)

`AtcPreLaneChange`

Off by default. Moves one lane at a time toward a freeway fork within 2 km. City turn preparation is limited to 500 m and requires verified current/total lane data (currently EV4). Also enables automatic left ATC lane changes. Both sides require fresh vehicle/lane inputs, a known dashed boundary, front clearance, rear-side information and sustained confirmation; missing information prevents a start.

<!-- CARROT:AUTO:BEGIN AtcPreLaneChange -->
<!-- CARROT:AUTO:SOURCE facts="9efe5d6cfd80c98a1d33163c41a54526fb40a59c876ca2d6aab83d5ea4ca8fa1" semantic="5ebc7ca25ca58ca6d2281fa9b329cf81453050f7ec8966df4bf8d4b047bdfb8b" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Steering \> Lane Change (Auto Turn)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AtcPreLaneChange -->

<!-- CARROT:MANUAL:BEGIN AtcPreLaneChange -->
<!-- CARROT:REVIEW reviewed-for="5ebc7ca25ca58ca6d2281fa9b329cf81453050f7ec8966df4bf8d4b047bdfb8b" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Moves one lane at a time toward a freeway fork within 2 km. City turn preparation is limited to 500 m and requires verified current/total lane data (currently EV4). Also enables automatic left ATC lane changes. Both sides require fresh vehicle/lane inputs, a known dashed boundary, front clearance, rear-side information and sustained confirmation; missing information prevents a start.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Used by Carrot ATC and by vNAVI with dedicated settings disabled. Off stops new preparation requests. Enabling it does not permit automatic starts with missing input data.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Actual CAN reception and driving validation remain separate checks. [Reference](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/lane-change.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AtcPreLaneChange -->

<!-- CARROT:SETTING:END AtcPreLaneChange -->
