<!-- CARROT:GENERATED schema="1" locale="en" group="BUTTON_UNIT" param="CruiseButtonLongDelay" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Cruise Button Long Delay (40)

**Menu:** Driving \> Buttons & Presets \> Speed Units

---

<!-- CARROT:SETTING:BEGIN CruiseButtonLongDelay -->
<a id="CruiseButtonLongDelay"></a>

## Cruise Button Long Delay (40)

`CruiseButtonLongDelay`

Hold time for a long press. Speed moves to the next 10 km/h or 10 mph mark.

<!-- CARROT:AUTO:BEGIN CruiseButtonLongDelay -->
<!-- CARROT:AUTO:SOURCE facts="228862bbe7c2a3fc721c2fdd416f2c530a0769187e0d60a0897077d4f7471bb3" semantic="d777268cc8228ad8eca01f1bbb523dfb37e359a3684f81951925d61ac58e66ef" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `40`
- **Range:** `30` ~ `100`
- **Step:** `10`
- **Menu:** Driving \> Buttons & Presets \> Speed Units
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CruiseButtonLongDelay -->

<!-- CARROT:MANUAL:BEGIN CruiseButtonLongDelay -->
<!-- CARROT:REVIEW reviewed-for="7156b031dff48c8b2a99b76175c1620036d0ffbe8df7af1cc39a39690ddb9f59" reviewed-at="2026-09-22T02:17:36+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Delay before the long-press action is triggered.

- **Higher:** Increases the applicable time or delay.
- **Lower:** Decreases the time or delay.

This delay applies to the separate +/- buttons on Volkswagen. Separate SET/RES act once on release regardless of hold duration, without repeated speed adjustments.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Verify the set-speed change amount and timing for both a single press and a long press.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/buttons-presets.md)

Speed +/− holds move to 10 km/h boundaries in metric mode or 10 mph boundaries in imperial mode. This setting changes only the hold delay.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CruiseButtonLongDelay -->

<!-- CARROT:SETTING:END CruiseButtonLongDelay -->
