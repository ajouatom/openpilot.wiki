<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_CANFD" param="CanfdBlinkerKickMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Lane Change Auto Blinker Send Mode

**Menu:** Vehicle & Hardware \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKickMode -->
<a id="CanfdBlinkerKickMode"></a>

## Lane Change Auto Blinker Send Mode

`CanfdBlinkerKickMode`

How Lane Change Auto Blinker sends its blinker command. Default 1. 0: only after the parking ECU answers the pause request and its stock SPAS frames stop; no answer, no lamp (the IONIQ 5 PE did not answer). 1: piggyback. If the ECU does not answer, panda sends our SPAS frame right behind each stock SPAS frame, so the same id never starts at the same moment and does not collide. If the ECU answers, same as 0. - Cars and wiring: the same as Lane Change Auto Blinker.

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKickMode -->
<!-- CARROT:AUTO:SOURCE facts="ba21836eadd77ae266baa342efec4c65491d5fdd5952629adf28c6de4fe7a508" semantic="86c469aee1255e5a221903e97dd43c6c84c5598caef63322ccc212f17d37daee" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `1`
- **Range:** `0` ~ `1`
- **Menu:** Vehicle & Hardware \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdBlinkerKickMode -->

<!-- CARROT:MANUAL:BEGIN CanfdBlinkerKickMode -->
<!-- CARROT:REVIEW reviewed-for="86c469aee1255e5a221903e97dd43c6c84c5598caef63322ccc212f17d37daee" reviewed-at="2026-11-16T08:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The acknowledgement mode requires the parking ECU to reply and its stock stream to become quiet. The fallback mode sends immediately after a fresh stock frame through Panda when the ECU does not reply.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

This applies to supported vehicles with Lane Change Auto Blinker enabled. Both modes require exclusive ownership shared with USB and BLE output.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CanfdBlinkerKickMode -->

<!-- CARROT:SETTING:END CanfdBlinkerKickMode -->
