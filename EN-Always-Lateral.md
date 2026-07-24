<!-- CARROT:GENERATED schema="1" locale="en" group="BASIC_START" param="AlwaysLateral" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Always Lateral

**Menu:** Driving \> Start & Auto \> Engage

---

<!-- CARROT:SETTING:BEGIN AlwaysLateral -->
<a id="AlwaysLateral"></a>

## Always Lateral

`AlwaysLateral`

Allow lateral control even when cruise is not active. 0: OFF, 1: ON

<!-- CARROT:AUTO:BEGIN AlwaysLateral -->
<!-- CARROT:AUTO:SOURCE facts="09ee5a30d618f38afd66e614cc2d6a86b9623f7b31bea2b33f964e6e04e97cf8" semantic="38681f75ee63f695b5060214c5ba1cc0a756f2637ebb3b25e6a7f938d45d22b6" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Start & Auto \> Engage
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AlwaysLateral -->

<!-- CARROT:MANUAL:BEGIN AlwaysLateral -->
<!-- CARROT:REVIEW reviewed-for="38681f75ee63f695b5060214c5ba1cc0a756f2637ebb3b25e6a7f938d45d22b6" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

- **On:** When lateral control is enabled in a forward-driving gear, steering can continue to follow the lane path while cruise is inactive.
- **Off:** Steering is available only while driving control is active.

This setting does not affect acceleration or braking.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Change this while safely parked, then confirm at the next drive start that the steering and cruise states switch as intended.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="IMPORTANT" -->
> [!IMPORTANT]
> This setting does not force lateral control on. If lateral control is off, enable it first with the applicable vehicle button or automatic-engagement setting.
<!-- CARROT:NOTICE:END -->

Steering output remains limited at standstill, below the vehicle-specific minimum steering speed, during steering faults, and while driver steering input temporarily suspends lateral control.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AlwaysLateral -->

<!-- CARROT:SETTING:END AlwaysLateral -->
