<!-- CARROT:GENERATED schema="1" locale="en" group="HUD_SCREEN" param="ClusterHudCameraViewMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# External HUD Camera View Mode(0)

**Menu:** Display \> External HUD \> Screen & Camera

---

<!-- CARROT:SETTING:BEGIN ClusterHudCameraViewMode -->
<a id="ClusterHudCameraViewMode"></a>

## External HUD Camera View Mode(0)

`ClusterHudCameraViewMode`

0: Default 1: Mode 1 (bottom view) 2: Road camera background

<!-- CARROT:AUTO:BEGIN ClusterHudCameraViewMode -->
<!-- CARROT:AUTO:SOURCE facts="e9dbe630705373d87c4382d07f7312f7cfbef09ad0eb214ecab184d514229ab5" semantic="51f165f147cfa0802afd9fc04c05b0e2a5dbfbeb17f955788f4c25e38081161a" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `2`
- **Step:** `1`
- **Menu:** Display \> External HUD \> Screen & Camera
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHudCameraViewMode -->

<!-- CARROT:MANUAL:BEGIN ClusterHudCameraViewMode -->
<!-- CARROT:REVIEW reviewed-for="51f165f147cfa0802afd9fc04c05b0e2a5dbfbeb17f955788f4c25e38081161a" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The selected value changes behavior as follows.

- `0` — Default
- `1` — Mode 1 (bottom view)
- `2` — Road camera background
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Choose a mode while checking display latency, clarity, and CPU use on the external HUD.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END ClusterHudCameraViewMode -->

<!-- CARROT:SETTING:END ClusterHudCameraViewMode -->
