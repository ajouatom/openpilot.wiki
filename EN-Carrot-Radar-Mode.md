<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_RADAR" param="CarrotRadarMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Carrot Radar Mode

**Menu:** Vehicle & Hardware \> Radar

---

<!-- CARROT:SETTING:BEGIN CarrotRadarMode -->
<a id="CarrotRadarMode"></a>

## Carrot Radar Mode

`CarrotRadarMode`

When enabled, continuously tracks vehicles with the front and corner radars to detect cut-ins, then uses Carrot Radar's new method of matching camera and radar information to select the vehicle ahead. On vehicles with neither corner-radar nor radar-track support, it behaves the same as the existing mode. This can change acceleration and braking, so use it only on a validated vehicle.

<!-- CARROT:AUTO:BEGIN CarrotRadarMode -->
<!-- CARROT:AUTO:SOURCE facts="6d7fd4b8d95996a4d6c278b1197b9251710b371122e5a03c2a381551d12e7415" semantic="236dbf1ea96c93fac5d00ef564dcd4cb9e019513dcaaae73b89ddf85c0585ebb" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Vehicle & Hardware \> Radar
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotRadarMode -->

<!-- CARROT:MANUAL:BEGIN CarrotRadarMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CarrotRadarMode -->

<!-- CARROT:SETTING:END CarrotRadarMode -->
