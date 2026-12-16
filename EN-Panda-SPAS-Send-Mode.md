<!-- CARROT:GENERATED schema="1" locale="en" group="INDICATOR_OUTPUT" param="CanfdBlinkerKickMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Panda/SPAS Send Mode

**Menu:** Vehicle & Hardware \> Indicator Control \> Output Device

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKickMode -->
<a id="CanfdBlinkerKickMode"></a>

## Panda/SPAS Send Mode

`CanfdBlinkerKickMode`

0: Require parking ECU response and stock transmission stop 1: If no response, send just after the stock signal (piggyback)

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKickMode -->
<!-- CARROT:AUTO:SOURCE facts="192ce7d064c2afe2511d0ed976f7ca8f775a8466b4ec1835e400d9340465b2cb" semantic="798abbe1b484f988c5769ebcdb00329905172c9143af4db1ef7f8f2f74440f01" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** Allow piggyback (`1`)
- **Range:** ECU reply required (`0`) ~ Allow piggyback (`1`)
- **Step:** `1`
- **Options:** `0` ECU reply required, `1` Allow piggyback
- **Menu:** Vehicle & Hardware \> Indicator Control \> Output Device
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdBlinkerKickMode -->

<!-- CARROT:MANUAL:BEGIN CanfdBlinkerKickMode -->
<!-- CARROT:REVIEW reviewed-for="39b365938614d9898789f1946499b9ea5fc7dc95d148705e3075f0890fc617d6" reviewed-at="2026-12-05T02:00:46.730235+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The acknowledgement mode requires the parking ECU to reply and its stock stream to become quiet. The fallback mode sends immediately after a fresh stock frame through Panda when the ECU does not reply.
In mode 1, a confirmed unanswered probe can be reused for 60 seconds from that probe while stock SPAS reception and output ownership remain healthy, avoiding another 0.4s reply wait on the next request. Interrupted reception, a new ECU reply, lost ownership, changed settings or expiry require another probe. Mode 0 still requires an ECU reply; stock-frame synchronization and driver cancellation remain.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

This applies to supported vehicles with Panda/SPAS Indicator Output enabled. Both modes require exclusive ownership shared with USB and BLE output.
This is a send-mode choice rather than an on/off switch: ECU reply required is 0 and Allow piggyback is 1. Existing values are retained.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CanfdBlinkerKickMode -->

<!-- CARROT:SETTING:END CanfdBlinkerKickMode -->
