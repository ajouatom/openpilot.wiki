<!-- CARROT:GENERATED schema="1" locale="en" group="HUD_RADAR" param="ClusterHudRadarDisplay" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# External HUD Radar Display(0)

**Menu:** Display \> External HUD \> Radar Display

---

<!-- CARROT:SETTING:BEGIN ClusterHudRadarDisplay -->
<a id="ClusterHudRadarDisplay"></a>

## External HUD Radar Display(0)

`ClusterHudRadarDisplay`

0: Merge nearby radar points 1: Show individual points

<!-- CARROT:AUTO:BEGIN ClusterHudRadarDisplay -->
<!-- CARROT:AUTO:SOURCE facts="f55644189810eef422498086172387f4f24cd55ac8fed07132b59c66b22238fb" semantic="eb33ca3b68ec0c725d985d0bab1c5895017e51a3df473a66c2ae77fb95c8a669" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Display \> External HUD \> Radar Display
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHudRadarDisplay -->

<!-- CARROT:MANUAL:BEGIN ClusterHudRadarDisplay -->
<!-- CARROT:REVIEW reviewed-for="c0542f70ce7ff639693facf6fed2c23f3d14b8dd10885a9e546818549e5afdce" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The selected value changes behavior as follows.

- `0` — Default (merge nearby radar points)
- `1` — Detail (raw radar points)
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

On the external HUD, observe the same lead and surrounding objects to verify displayed targets, distance, and source distinction.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END ClusterHudRadarDisplay -->

<!-- CARROT:SETTING:END ClusterHudRadarDisplay -->
