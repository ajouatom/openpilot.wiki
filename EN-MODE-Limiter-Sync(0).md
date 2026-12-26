<!-- CARROT:GENERATED schema="1" locale="en" group="BUTTON_MODE" param="ModeLimiterSync" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# MODE Limiter Sync(0)

**Menu:** Driving \> Buttons & Presets \> Button Modes

---

<!-- CARROT:SETTING:BEGIN ModeLimiterSync -->
<a id="ModeLimiterSync"></a>

## MODE Limiter Sync(0)

`ModeLimiterSync`

On legacy CAN Hyundai/Kia with openpilot longitudinal control, selecting the stock limiter with MODE switches cruise main off. Steering assistance may also disengage. Restart after changing.

<!-- CARROT:AUTO:BEGIN ModeLimiterSync -->
<!-- CARROT:AUTO:SOURCE facts="2f8d92d2b0b46ce3a105740304e7d4835b7b12a1e90f8189b10d07addcaaf88d" semantic="e7c4830e65bb44f3544bc164e1d78f68b7e4250ad7399067404d7f7c981fa305" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Buttons & Presets \> Button Modes
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ModeLimiterSync -->

<!-- CARROT:MANUAL:BEGIN ModeLimiterSync -->
<!-- CARROT:REVIEW reviewed-for="e7c4830e65bb44f3544bc164e1d78f68b7e4250ad7399067404d7f7c981fa305" reviewed-at="2026-12-26T05:26:19Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Applies to legacy CAN Hyundai and Kia vehicles with openpilot longitudinal control. When enabled, pressing the stock limiter switch turns cruise main off. When disabled, only the normal cruise main switch affects this toggle.

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> Selecting the limiter disengages active cruise control. Steering assistance also disengages if Always Lateral is off.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Use this if MODE gets stuck in limiter mode on a vehicle such as the first-generation Kona Electric. Restart after changing the setting. While parked, check that MODE cycles through cruise, limiter, off and back to cruise.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

CAN-FD and vehicles using the separate CRUISE_BUTTON_ALT signal are excluded. Cruise main takes priority when both buttons are pressed together.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END ModeLimiterSync -->

<!-- CARROT:SETTING:END ModeLimiterSync -->
