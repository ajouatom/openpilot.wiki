<!-- CARROT:GENERATED schema="1" locale="en" group="HUD_SCREEN" param="ClusterHudEncoder" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# External HUD Encoder(0)

**Menu:** Display \> External HUD \> Screen & Camera

---

<!-- CARROT:SETTING:BEGIN ClusterHudEncoder -->
<a id="ClusterHudEncoder"></a>

## External HUD Encoder(0)

`ClusterHudEncoder`

0: Auto (Hardware H264 -\> Software H264 -\> JPEG) 1: JPEG 2: Hardware H264 3: Software H264 (ffmpeg/libx264) S3 Wi-Fi automatically selects H.264 after confirming firmware 1.2.0 support. This setting selects its hardware/software encoder, not the Wi-Fi codec. Older firmware uses JPEG.

<!-- CARROT:AUTO:BEGIN ClusterHudEncoder -->
<!-- CARROT:AUTO:SOURCE facts="5739f6f73d39354836ce768681dd913557c22cc264066f8c008ca56147639a13" semantic="bfbf70df61e7ca677ecf0cdf6ba8f498aa2ce1b76fb9fc7641423889a6f5810c" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `3`
- **Step:** `1`
- **Menu:** Display \> External HUD \> Screen & Camera
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHudEncoder -->

<!-- CARROT:MANUAL:BEGIN ClusterHudEncoder -->
<!-- CARROT:REVIEW reviewed-for="025ef865567c473bd84b58ab05212c6f3e7bbd3bcdc12788db3b9fe5533089b8" reviewed-at="2026-10-14T22:19:46+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The selected value changes behavior as follows.

- `0` — Auto (Hardware H264 -> Software H264 -> JPEG)
- `1` — JPEG
- `2` — Hardware H264
- `3` — Software H264 (ffmpeg/libx264)
Registered ESP32-S3 Wi-Fi output uses JPEG regardless of this selection. Direct USB output retains the existing encoder choices.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Choose a mode while checking display latency, clarity, and CPU use on the external HUD.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END ClusterHudEncoder -->

<!-- CARROT:SETTING:END ClusterHudEncoder -->
