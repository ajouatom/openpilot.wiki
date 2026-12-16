<!-- CARROT:GENERATED schema="1" locale="en" group="INDICATOR_LEVER" param="BlinkerLatchedTurn" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Turn-signal lever selects turn / lane change (km/h, 0=off)

**Menu:** Vehicle & Hardware \> Indicator Control \> Lever Behavior

---

<!-- CARROT:SETTING:BEGIN BlinkerLatchedTurn -->
<a id="BlinkerLatchedTurn"></a>

## Turn-signal lever selects turn / lane change (km/h, 0=off)

`BlinkerLatchedTurn`

0: Off Up to this speed, latch the stalk after two tap flashes to indicate a turn. Otherwise treated as a lane change. Supported Hyundai CAN-FD only.

<!-- CARROT:AUTO:BEGIN BlinkerLatchedTurn -->
<!-- CARROT:AUTO:SOURCE facts="b1152170c7215316f7b570d2dfbe6dca0a8de89487d86e590a31d232802d2664" semantic="deb60f74d520e0d4a00b8d3120d23d6918e9ed0d9e53ee22c1d8c04447846804" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0km/h`
- **Range:** `0km/h` ~ `80km/h`
- **Step:** `5`
- **Display unit:** `km/h`
- **Menu:** Vehicle & Hardware \> Indicator Control \> Lever Behavior
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END BlinkerLatchedTurn -->

<!-- CARROT:MANUAL:BEGIN BlinkerLatchedTurn -->
<!-- CARROT:REVIEW reviewed-for="76514ada656e4e01d74e337bcc01f3dc8948509aca88bc57278eade000b25502" reviewed-at="2026-10-14T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

At or below the selected speed, one-touch followed by two lamp lightings and then latching requests a turn. An ordinary latch or one-touch requests a lane change; raising the value extends the speed range for the turn gesture. Zero preserves the existing classifier.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Requires supported Hyundai CAN-FD lever signals. Above the selected speed, the same gesture requests a lane change.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

With metric mode off, web display, numeric entry and +/− use mph. Entries are rounded to existing storage precision and redisplayed. Description examples retain their explicitly stated units. Existing saved values and profiles are not migrated.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END BlinkerLatchedTurn -->

<!-- CARROT:SETTING:END BlinkerLatchedTurn -->
