<!-- CARROT:GENERATED schema="1" locale="en" group="SYS_YOUTUBE" param="CarrotYouTubeQuality" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# YouTube Quality

**Menu:** System \> Record & Power \> YouTube Live

---

<!-- CARROT:SETTING:BEGIN CarrotYouTubeQuality -->
<a id="CarrotYouTubeQuality"></a>

## YouTube Quality

`CarrotYouTubeQuality`

Stream video 0: Low (data saving) 1: Medium (front) 2: High (clear front) 3: Wide (wide view)

<!-- CARROT:AUTO:BEGIN CarrotYouTubeQuality -->
<!-- CARROT:AUTO:SOURCE facts="7f3c85228ca25f99e534722c7370ebfac06890ab64dae80e0897efb7e1e2f827" semantic="ba24c368a5c45769ae2f0b002fb5812c443e966dda941c62b8121a1e703d4f89" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `3`
- **Step:** `1`
- **Menu:** System \> Record & Power \> YouTube Live
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotYouTubeQuality -->

<!-- CARROT:MANUAL:BEGIN CarrotYouTubeQuality -->
<!-- CARROT:REVIEW reviewed-for="ba24c368a5c45769ae2f0b002fb5812c443e966dda941c62b8121a1e703d4f89" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The selected value changes behavior as follows.

- `0` — Low (data saving)
- `1` — Medium (front)
- `2` — High (clear front)
- `3` — Wide (wide view)
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Finish stream setup while parked, then use a test stream to verify video, audio, captions, and upload status.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CarrotYouTubeQuality -->

<!-- CARROT:SETTING:END CarrotYouTubeQuality -->
