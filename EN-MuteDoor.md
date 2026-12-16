<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_DM" param="MuteDoor" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# MuteDoor

**Menu:** Vehicle & Hardware \> Driver Monitor

---

<!-- CARROT:SETTING:BEGIN MuteDoor -->
<a id="MuteDoor"></a>

## MuteDoor

`MuteDoor`

Ignore open doors. Door warnings may be suppressed.

<!-- CARROT:AUTO:BEGIN MuteDoor -->
<!-- CARROT:AUTO:SOURCE facts="6d63e0b5b70bb54653fc715f5296e9db21cde29af18125c673d2cb26c221dfe3" semantic="5eee0d498ce2932a332f8fbf21d49814c465a0c6eb2f8a8b925f8e556bf10b92" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Vehicle & Hardware \> Driver Monitor
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END MuteDoor -->

<!-- CARROT:MANUAL:BEGIN MuteDoor -->
<!-- CARROT:REVIEW reviewed-for="2e4b627828fbc876d79a4469748d14cb1cd2ea8824c9f737817ecc770bcaf8db" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

- **On:** Does not add the door-open state as a driving-blocking event.
- **Off:** Raises the door-open event when a door is open.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Change this while parked, then verify driver monitoring and vehicle warning states on the next drive.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> When enabled, an open door is excluded from driving-blocking events. Verify manually that all doors are closed before moving.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END MuteDoor -->

<!-- CARROT:SETTING:END MuteDoor -->
