<!-- CARROT:GENERATED schema="1" locale="en" group="ATC_GENERAL" param="AutoTurnControlSpeedTurn" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC: Turn Speed(20)

**Menu:** ATC · Auto Turn \> General ATC

---

<!-- CARROT:SETTING:BEGIN AutoTurnControlSpeedTurn -->
<a id="AutoTurnControlSpeedTurn"></a>

## ATC: Turn Speed(20)

`AutoTurnControlSpeedTurn`

Target speed during a turn. 0: Off

<!-- CARROT:AUTO:BEGIN AutoTurnControlSpeedTurn -->
<!-- CARROT:AUTO:SOURCE facts="284d29b7314ea29cff2b10ee8e1a146b9dc18ffe89b0d518a9aac71c31afb7d5" semantic="343ab947f2017113e8b11038c40baf40d708b938439fde241f23947ddcde4049" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `20km/h`
- **Range:** `0km/h` ~ `100km/h`
- **Step:** `5`
- **Display unit:** `km/h`
- **Menu:** ATC · Auto Turn \> General ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoTurnControlSpeedTurn -->

<!-- CARROT:MANUAL:BEGIN AutoTurnControlSpeedTurn -->
<!-- CARROT:REVIEW reviewed-for="faad48b2a790f2c99af8ac2842c96d8e3a430972367fdf5e0eb2fa6ebfc3f18f" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

(APN)0: not use, Turn Speed.

- **Higher:** Raises the applicable speed or speed threshold.
- **Lower:** Lowers the speed or threshold.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Test where lane markings are clear and nearby traffic is absent, checking the wait, lane validation, and completion timing after signaling.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="NOTE" -->
> [!NOTE]
> `0` disables the ATC turn target speed.
<!-- CARROT:NOTICE:END -->

With metric mode off, web display, numeric entry and +/− use mph. Entries are rounded to existing storage precision and redisplayed. Description examples retain their explicitly stated units. Existing saved values and profiles are not migrated.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoTurnControlSpeedTurn -->

<!-- CARROT:SETTING:END AutoTurnControlSpeedTurn -->
