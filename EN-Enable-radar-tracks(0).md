<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_RADAR" param="EnableRadarTracks" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Enable radar tracks(0)

**Menu:** Vehicle & Hardware \> Radar

---

<!-- CARROT:SETTING:BEGIN EnableRadarTracks -->
<a id="EnableRadarTracks"></a>

## Enable radar tracks(0)

`EnableRadarTracks`

-2: VOACC vision-only test -1: Always use SCC without vision matching; vision if absent 0: Match SCC to vision; vision if it fails 1: Match front radar without SCC; vision if it fails 2: Match front radar + low-speed SCC; vision if it fails 3: If front-radar vision matching fails, always use SCC; vision if absent New vision requires prob \>= 0.40; forced SCC ignores lateral position Legacy Mando 32/64-slot variants are detected automatically

<!-- CARROT:AUTO:BEGIN EnableRadarTracks -->
<!-- CARROT:AUTO:SOURCE facts="3e11a2ff87ace7cc6267cfc93c90ea06e7ca9c567da91cf451ac8e90c6fe7d63" semantic="838d81486748755534ae9b3220ce2fdba3cbdd36e00058ce8af5e0820c03b8c0" review="needs_review" -->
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

The selected value determines the L1 radar sources and vision matching policy.

- `-2` — Test vision-only control.
- `-1` — Use SCC without vision matching; use vision when SCC is absent.
- `0` — Match SCC to vision; use vision when matching fails.
- `1` — Match front radar without SCC to vision; use vision when matching fails.
- `2` — Match front radar and low-speed SCC to vision; use vision when matching fails.
- `3` — Use SCC when front-radar/vision matching fails; use vision when SCC is absent.

A new stationary front-radar object becomes L1 only after corresponding vision or a matching corner object confirms it. Long-range observation age and high track quality alone cannot authorize it; corner confirmation requires continuous agreement in range, lateral position, and speed.

When a separate measured moving target agrees with the visual position and speed, that vision cannot authorize or retain a different stationary reflection. A nearby high-quality stationary return needs its own matching corner evidence when its speed contradicts that moving vehicle. Corner confirmation belongs to the selected object itself. A front-only return whose range and speed both diverge from vision is released even when it is closer.

If an unconfirmed stationary front without corresponding corner corroboration loses visual support beyond the permitted 0.10-second hold, both its pending identity and confirmation start time reset. Renewed detection must complete three supported frames and a fresh 0.25-second confirmation; elapsed time from the interrupted detection is not reused.

For an already selected moving front vehicle, the range guard uses the model’s distance uncertainty instead of discarding radar solely because it is more than 8 m farther away. Both radar and vision must indicate motion above 4 m/s and remain central to the model path. The same front must stay measured and physically continuous, with no gap longer than 0.15 seconds. Its allowed farther-than-vision difference is `max(8 m, min(15 m, 15% of vision distance, 1.5 × xStd))`. Fresh IDs, missing matches, invalid paths, position or speed jumps, and precise nearer vision do not inherit that allowance. This adds no confirmation delay and does not prevent a better matching nearer front vehicle from becoming L1. A retained lead uses radar distance and speed; it does not average them with the visual estimates.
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
