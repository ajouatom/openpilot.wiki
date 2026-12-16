<!-- CARROT:GENERATED schema="1" locale="en" group="BUTTON_MODE" param="CancelButtonMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Cancel Button Mode(0)

**Menu:** Driving \> Buttons & Presets \> Button Modes

---

<!-- CARROT:SETTING:BEGIN CancelButtonMode -->
<a id="CancelButtonMode"></a>

## Cancel Button Mode(0)

`CancelButtonMode`

0: Cancel speed control 1: Cancel speed control and steering

<!-- CARROT:AUTO:BEGIN CancelButtonMode -->
<!-- CARROT:AUTO:SOURCE facts="6c4118c9511501c0171987017f2bad02ea76f7611df4d81769ddb54a6bad6af2" semantic="b9fb5cb773aed3ae5bb7da13b740b3445f0062e552cc6771be6b88534b15cbf0" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Buttons & Presets \> Button Modes
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CancelButtonMode -->

<!-- CARROT:MANUAL:BEGIN CancelButtonMode -->
<!-- CARROT:REVIEW reviewed-for="3a5b61a8a0ff59fd0ac9cd4cb53b19b9c3f8b4e3a4a5aaae74449a4c4e87df04" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The selected value changes behavior as follows.

- `0` — Long control
- `1` — Long + Lateral
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Select the mode while parked, then verify short-press, long-press, and cancel behavior separately.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/buttons-presets.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CancelButtonMode -->

<!-- CARROT:SETTING:END CancelButtonMode -->
