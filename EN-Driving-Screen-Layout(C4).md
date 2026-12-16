<!-- CARROT:GENERATED schema="1" locale="en" group="DISP_BRIGHT" param="ShowModelView" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Driving Screen Layout(C4)

**Menu:** Display \> Brightness & View

---

<!-- CARROT:SETTING:BEGIN ShowModelView -->
<a id="ShowModelView"></a>

## Driving Screen Layout(C4)

`ShowModelView`

Speed and alerts stay visible even with the camera and path hidden. With an external HUD, its on-device camera setting takes priority.

<!-- CARROT:AUTO:BEGIN ShowModelView -->
<!-- CARROT:AUTO:SOURCE facts="969b254db3b7f717de21858240a187bea88dff06821cf159e0a4fa1b91850021" semantic="5d0063eeb9b8ab9cea6fe73e30a6570b6ee1cdb82d23babd6f5affdf05b96c13" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** 0 Camera + lanes/path (`0`)
- **Range:** 0 Camera + lanes/path (`0`) ~ 3 Hide both (`3`)
- **Step:** `1`
- **Options:** `0` 0 Camera + lanes/path, `1` 1 Camera only, `2` 2 Lanes/path only, `3` 3 Hide both
- **Menu:** Display \> Brightness & View
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ShowModelView -->

<!-- CARROT:MANUAL:BEGIN ShowModelView -->
<!-- CARROT:REVIEW reviewed-for="c8040075196baa91f6b37ffa483d6e1197e44f8bd97dd6bfca9c50ab762b41de" reviewed-at="2026-10-08T09:28:59.208385+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Select the video and graphics on the C4 driving screen. Lane/path graphics include lead-vehicle markers.

- `0` — Show lanes/path over camera video.
- `1` — Show camera video only.
- `2` — Show lanes/path on a black background.
- `3` — Hide camera video and lanes/path. Speed, alerts, and driver status stay visible.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

The setting applies regardless of brightness, with no extra wait after entering driving mode. Changes while driving appear within about five seconds without rebooting.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

This setting does not apply to C3/C3X. With an external HUD connected, `ShowCameraWithCluster=0` hides both the on-device camera and lanes/path regardless of this choice.

Camera capture, driving decisions, and vehicle control are unchanged.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END ShowModelView -->

<!-- CARROT:SETTING:END ShowModelView -->
