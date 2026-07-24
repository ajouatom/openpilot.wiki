<!-- CARROT:GENERATED schema="1" locale="en" group="SYS_YOUTUBE" param="CarrotYouTubeTimestamp" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# YouTube Time Caption

**Menu:** System \> Record & Power \> YouTube Live

---

<!-- CARROT:SETTING:BEGIN CarrotYouTubeTimestamp -->
<a id="CarrotYouTubeTimestamp"></a>

## YouTube Time Caption

`CarrotYouTubeTimestamp`

Send the current time as embedded CEA-608/708 captions without re-encoding video. Before streaming, select Embedded 608/708 under Live Control Room \> Stream settings \> Captions. It cannot be enabled from the completed video's edit page. 0: OFF, 1: ON

<!-- CARROT:AUTO:BEGIN CarrotYouTubeTimestamp -->
<!-- CARROT:AUTO:SOURCE facts="2ba3631689e6b3cb2bb9d909b9dca7d43e1d373511991a39ad21b5e380e0db32" semantic="122b5a9fd85ecfaaf4c18f822952cba3de3d6e5db93200a83c33fe791e371174" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** System \> Record & Power \> YouTube Live
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotYouTubeTimestamp -->

<!-- CARROT:MANUAL:BEGIN CarrotYouTubeTimestamp -->
<!-- CARROT:REVIEW reviewed-for="122b5a9fd85ecfaaf4c18f822952cba3de3d6e5db93200a83c33fe791e371174" reviewed-at="2026-07-24T16:44:29+09:00" -->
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
> Before starting the stream, select Embedded 608/708 captions in YouTube Live Control Room.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CarrotYouTubeTimestamp -->

<!-- CARROT:SETTING:END CarrotYouTubeTimestamp -->
