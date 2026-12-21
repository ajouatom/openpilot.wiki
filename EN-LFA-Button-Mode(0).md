<!-- CARROT:GENERATED schema="1" locale="en" group="BUTTON_MODE" param="LfaButtonMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# LFA Button Mode(0)

**Menu:** Driving \> Buttons & Presets \> Button Modes

---

<!-- CARROT:SETTING:BEGIN LfaButtonMode -->
<a id="LfaButtonMode"></a>

## LFA Button Mode(0)

`LfaButtonMode`

0: Toggle steering assistance 1: Slow to a stop and wait 2: Use LFA for Carrot Cruise Tap and release to enable Carrot Cruise in mode 0, toggle it in modes 1–2 or toggle Carrot standby in mode 3. Engage regular cruise separately in mode 3. A long press toggles the lane mode speed condition.

<!-- CARROT:AUTO:BEGIN LfaButtonMode -->
<!-- CARROT:AUTO:SOURCE facts="f7164c955a5e213726144321db55786f8c438b5890ba227880cb8bcc1a7344e7" semantic="1ec718c9319bd036a161d67b63e469fe930c82efd3bd025358a5decc94b2f9ba" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `2`
- **Step:** `1`
- **Menu:** Driving \> Buttons & Presets \> Button Modes
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LfaButtonMode -->

<!-- CARROT:MANUAL:BEGIN LfaButtonMode -->
<!-- CARROT:REVIEW reviewed-for="1ec718c9319bd036a161d67b63e469fe930c82efd3bd025358a5decc94b2f9ba" reviewed-at="2026-12-21T01:09:40+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

On a short press, 0 toggles steering assistance, 1 arms the decelerate-to-stop function and 2 assigns LFA to Carrot Cruise.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

With 2 selected, a tap enables Carrot Cruise in mode 0, toggles it in modes 1 and 2, and toggles standby in mode 3. Gray **Carrot** confirms the button input in mode 3. Engage regular cruise separately.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

A long press toggles the lane mode speed condition. If no label appears after a tap, check for a hold message and confirm the vehicle supports LFA input.

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/buttons-presets.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END LfaButtonMode -->

<!-- CARROT:SETTING:END LfaButtonMode -->
