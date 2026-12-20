<!-- CARROT:GENERATED schema="1" locale="en" group="BUTTON_MODE" param="LfaButtonMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# LFA Button Mode(0)

**Menu:** Driving \> Buttons & Presets \> Button Modes

---

<!-- CARROT:SETTING:BEGIN LfaButtonMode -->
<a id="LfaButtonMode"></a>

## LFA Button Mode(0)

`LfaButtonMode`

0: Standard 1: Slow to a stop and wait 2: Enable Carrot Cruise (short presses toggle it in Parallax modes 1 and 2, pause or resume automatic selection in mode 3)

<!-- CARROT:AUTO:BEGIN LfaButtonMode -->
<!-- CARROT:AUTO:SOURCE facts="e374fadbd7ae789b61a0e26afc99997cc7b6561457a944eaa21e0230add15680" semantic="04210d717284b213a7eb5201e49e3e073428ec81c971ba9c7d1efede9deef972" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `2`
- **Step:** `1`
- **Menu:** Driving \> Buttons & Presets \> Button Modes
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LfaButtonMode -->

<!-- CARROT:MANUAL:BEGIN LfaButtonMode -->
<!-- CARROT:REVIEW reviewed-for="9c4b44838ae0dcff4397e38c706817d14778d81d616a5617a32fbc5b2d88e8ff" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The selected value changes behavior as follows.

- `0` — General
- `1` — Decel&Stop, leadCar ready
- `2` — CarrotCruise
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Select the mode while parked, then verify short-press, long-press, and cancel behavior separately.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/buttons-presets.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END LfaButtonMode -->

<!-- CARROT:SETTING:END LfaButtonMode -->
