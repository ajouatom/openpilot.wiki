<!-- CARROT:GENERATED schema="1" locale="en" group="SYS_YOUTUBE" param="CarrotYouTubeLive" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# YouTube Live

**Menu:** System \> Record & Power \> YouTube Live

---

<!-- CARROT:SETTING:BEGIN CarrotYouTubeLive -->
<a id="CarrotYouTubeLive"></a>

## YouTube Live

`CarrotYouTubeLive`

Stream the selected driving camera to YouTube Live. 0: OFF, 1: ON

<!-- CARROT:AUTO:BEGIN CarrotYouTubeLive -->
<!-- CARROT:AUTO:SOURCE facts="090d96037d6ea010bc5b254d29ea9b79fa1a9d585101b749fbac106771bf241c" semantic="30151fca6f30cd7cd19855fdd07de5418e022feee56218c9f1d1dab36daedb91" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** System \> Record & Power \> YouTube Live
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotYouTubeLive -->

<!-- CARROT:MANUAL:BEGIN CarrotYouTubeLive -->
<!-- CARROT:REVIEW reviewed-for="30151fca6f30cd7cd19855fdd07de5418e022feee56218c9f1d1dab36daedb91" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The selected value changes behavior as follows.

- `0` — OFF
- `1` — ON
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Finish stream setup while parked, then use a test stream to verify video, audio, captions, and upload status.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="IMPORTANT" -->
> [!IMPORTANT]
> A stream key and network connection are required. Streaming uses camera encoding, memory, and upload bandwidth.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CarrotYouTubeLive -->

<!-- CARROT:SETTING:END CarrotYouTubeLive -->
