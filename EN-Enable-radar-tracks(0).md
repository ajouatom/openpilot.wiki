<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_RADAR" param="EnableRadarTracks" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Enable radar tracks(0)

**Menu:** Vehicle & Hardware \> Radar

---

<!-- CARROT:SETTING:BEGIN EnableRadarTracks -->
<a id="EnableRadarTracks"></a>

## Enable radar tracks(0)

`EnableRadarTracks`

-2: VOACC vision-only test -1: Always use SCC without vision matching; vision if absent 0: Match SCC to vision; vision if it fails 1: Match front radar without SCC; vision if it fails 2: Match front radar + low-speed SCC; vision if it fails 3: If front-radar vision matching fails, always use SCC; vision if absent New vision requires prob \>= 0.40; forced SCC ignores lateral position

<!-- CARROT:AUTO:BEGIN EnableRadarTracks -->
<!-- CARROT:AUTO:SOURCE facts="d1ac64bb8f7e56ce245d4934cc37c3fbd293d60f48d390d357214a85e75cd2a1" semantic="431569381a0ad40e958fc8b995d1da920b0da93c10d611d9748a596ff1453796" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** `0`
- **Range:** `-2` ~ `3`
- **Step:** `1`
- **Menu:** Vehicle & Hardware \> Radar
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END EnableRadarTracks -->

<!-- CARROT:MANUAL:BEGIN EnableRadarTracks -->
<!-- CARROT:REVIEW reviewed-for="3cf7c6bc1b0e46e53e8ec354e204b3ccc27240cc271b8b53c5acf6007208e881" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The selected value changes behavior as follows.

- `-2` — VOACC vision-only test
- `-1` — Always use SCC
- `0` — Use SCC radar
- `1` — Use radar tracks
- `2` — Radar tracks + low-speed SCC
- `3` — Radar tracks + low-speed SCC + cut-in vehicles + stealth vehicles
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

On a supported radar configuration, change one item at a time and verify detection and tracking under the same lead and cut-in conditions.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="WARNING" -->
> [!WARNING]
> Physical radar presence alone does not prove support. Verify message reception and tracking on the same vehicle configuration.
<!-- CARROT:NOTICE:END -->

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/radar.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END EnableRadarTracks -->

<!-- CARROT:SETTING:END EnableRadarTracks -->
