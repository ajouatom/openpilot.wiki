<!-- CARROT:GENERATED schema="1" locale="en" group="BASIC_AUTOCRUISE" param="CruiseOnDist" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# CruiseOnDist(0cm)

**Menu:** Driving \> Start & Auto \> Auto Cruise

---

<!-- CARROT:SETTING:BEGIN CruiseOnDist -->
<a id="CruiseOnDist"></a>

## CruiseOnDist(0cm)

`CruiseOnDist`

A positive distance enables cruise within that range after pedal release. With Auto Cruise 1, cruise may resume earlier when approaching a slowing lead at low speed.

<!-- CARROT:AUTO:BEGIN CruiseOnDist -->
<!-- CARROT:AUTO:SOURCE facts="729813671837607c5cc0f8c5d23c203c781676a5a51bf2f585c57c32e249949e" semantic="d6377d0568395e386b2687b8e95221b9c58002cf3060ea29d839fe64703a30b8" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0cm`
- **Range:** `0cm` ~ `2500cm`
- **Step:** `50`
- **Display unit:** `cm`
- **Menu:** Driving \> Start & Auto \> Auto Cruise
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CruiseOnDist -->

<!-- CARROT:MANUAL:BEGIN CruiseOnDist -->
<!-- CARROT:REVIEW reviewed-for="d6377d0568395e386b2687b8e95221b9c58002cf3060ea29d839fe64703a30b8" reviewed-at="2026-12-22T00:49:08.326935+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

A higher value allows cruise to engage at a greater distance after pedal release. Zero disables this distance trigger and early low-speed engagement. Other automatic engagement conditions remain available.

With Auto Cruise 1, lateral assistance active and both pedals released, cruise can engage beyond this distance when crawling toward a slowing lead. This requires openpilot to handle cruise engagement.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Change one item at a time and compare the cruise activation point and set speed under the same start, accelerator, and lead-vehicle conditions.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

With metric mode off, web display, numeric entry and +/− use ft. Entries are rounded to existing storage precision and redisplayed. Description examples retain their explicitly stated units. Existing saved values and profiles are not migrated.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CruiseOnDist -->

<!-- CARROT:SETTING:END CruiseOnDist -->
