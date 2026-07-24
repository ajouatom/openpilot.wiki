<!-- CARROT:GENERATED schema="1" locale="en" group="HUD_SCREEN" param="ClusterHudLiveFps" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# External HUD Live FPS Limit(1)

**Menu:** Display \> External HUD \> Screen & Camera

---

<!-- CARROT:SETTING:BEGIN ClusterHudLiveFps -->
<a id="ClusterHudLiveFps"></a>

## External HUD Live FPS Limit(1)

`ClusterHudLiveFps`

0: Uncapped (diagnostic) 1: 10 FPS (default) 2: 20 FPS 3: 30 FPS 4: 40 FPS 5: 50 FPS 6: 60 FPS

<!-- CARROT:AUTO:BEGIN ClusterHudLiveFps -->
<!-- CARROT:AUTO:SOURCE facts="89428eb8e1e86fb7a528cd237d8f1f77b8a5fdf0123f94ce7fff5f78506fe23b" semantic="81d4275285b8674b7d348c5891271293aad4806d55c49f55d79ac47f43de9534" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** `1`
- **Range:** `0` ~ `6`
- **Step:** `1`
- **Menu:** Display \> External HUD \> Screen & Camera
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHudLiveFps -->

<!-- CARROT:MANUAL:BEGIN ClusterHudLiveFps -->
<!-- CARROT:REVIEW reviewed-for="81d4275285b8674b7d348c5891271293aad4806d55c49f55d79ac47f43de9534" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The selected value changes behavior as follows.

- `0` — Uncapped (diagnostic)
- `1` — 10 FPS (default)
- `2` — 20 FPS
- `3` — 30 FPS
- `4` — 40 FPS
- `5` — 50 FPS
- `6` — 60 FPS
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Choose a mode while checking display latency, clarity, and CPU use on the external HUD.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END ClusterHudLiveFps -->

<!-- CARROT:SETTING:END ClusterHudLiveFps -->
