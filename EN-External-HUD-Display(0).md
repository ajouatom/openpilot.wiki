<!-- CARROT:GENERATED schema="1" locale="en" group="HUD_BASIC" param="ClusterHud" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# External HUD Display(0)

**Menu:** Display \> External HUD \> Basic

---

<!-- CARROT:SETTING:BEGIN ClusterHud -->
<a id="ClusterHud"></a>

## External HUD Display(0)

`ClusterHud`

0: Off 1: TURZX 9.2 inch Applies to a direct USB HUD or a registered ESP32-S3 Wi-Fi HUD. A HUD connected to Jetson starts automatically regardless of this setting. The display turns off with ignition; HUD Debug controls always-on output. Device output is 10 FPS, or 5 FPS with an active eGPU. Jetson output is 10 FPS. CPU placement and priority are managed automatically. Updated C4 and S3 firmware 1.2.0 automatically use H.264; older firmware uses JPEG. The target is 15 FPS, capped at 10 FPS with an active eGPU; actual speed depends on wireless conditions. Initial USB or phone registration and the same 2.4 GHz network are required.

<!-- CARROT:AUTO:BEGIN ClusterHud -->
<!-- CARROT:AUTO:SOURCE facts="efcd2d63752ae53d296171e52e797ecb65a715b0319d6a241a1e11b581cf3e7f" semantic="17e8e51b49d27978d564c982b7216d47db6b18c9d4a636e239f4306d3b9cdf96" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Display \> External HUD \> Basic
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHud -->

<!-- CARROT:MANUAL:BEGIN ClusterHud -->
<!-- CARROT:REVIEW reviewed-for="17e8e51b49d27978d564c982b7216d47db6b18c9d4a636e239f4306d3b9cdf96" reviewed-at="2026-10-16T21:40:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Switches a direct USB or registered S3 HUD on or off. A HUD attached to Jetson starts automatically regardless of this setting.

Updated C4 and S3 firmware 1.2.0 automatically use H.264; older firmware or missing capability replies use JPEG. The target is 15 FPS, capped at 10 FPS with an active eGPU; actual speed depends on content and wireless conditions.

[Installation, firmware and registration](https://upload.shind0.synology.me/models/carrot-s3/index.html) explains the one-time S3 1.2.0 update. Wi-Fi/C4 registration is preserved, and the display reconnects on the same 2.4 GHz network.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

The display normally turns off with ignition. Use an always-on HUD Debug mode for offroad output; brightness and layout still use the existing HUD settings.

The Jetson HUD shows Jetson temperature and warns near its configured thermal limits. Check the fan and ventilation when warned.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END ClusterHud -->

<!-- CARROT:SETTING:END ClusterHud -->
