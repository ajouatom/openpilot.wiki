<!-- CARROT:GENERATED schema="1" locale="en" group="HUD_SCREEN" param="ClusterHudCameraViewMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# External HUD Camera View Mode(0)

**Menu:** Display \> External HUD \> Screen & Camera

---

<!-- CARROT:SETTING:BEGIN ClusterHudCameraViewMode -->
<a id="ClusterHudCameraViewMode"></a>

## External HUD Camera View Mode(0)

`ClusterHudCameraViewMode`

0: Default 1: Lower view 2: Standard front camera 3: Wide front camera 4: Switch cameras by speed

<!-- CARROT:AUTO:BEGIN ClusterHudCameraViewMode -->
<!-- CARROT:AUTO:SOURCE facts="735b425790b9c2d90d802d6c6f896f595e6b81a3afb283550c8e66e33010cc60" semantic="afdee792de0a93c473a35f85f3a8f99814e3aea95f29aa8a60a83b5c63fadd5f" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** Default (`0`)
- **Range:** Default (`0`) ~ Speed automatic (`4`)
- **Step:** `1`
- **Options:** `0` Default, `1` Bottom view, `2` Narrow camera, `3` Wide camera, `4` Speed automatic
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
