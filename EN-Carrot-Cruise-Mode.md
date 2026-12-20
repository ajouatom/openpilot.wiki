<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_CARROT" param="CarrotCruiseMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Carrot Cruise Mode

**Menu:** Driving \> Cruise & Gap \> Carrot Cruise

---

<!-- CARROT:SETTING:BEGIN CarrotCruiseMode -->
<a id="CarrotCruiseMode"></a>

## Carrot Cruise Mode

`CarrotCruiseMode`

Parallax while Carrot Cruise is active 0: Standard 1: Acceleration and braking only 2: Acceleration, braking and steering 3: Off at startup. Tap LFA (button mode 2) to toggle PX READY. With cruise engaged, use both axes at signal stops, after straight departures and near turns or forks. Extra deceleration only for curves and stopped vehicles Modes 1–3 send microphone features to Jetson over USB. Works without audio. Select Springbock and reboot both the comma and Jetson. Internet required for first setup. Standard control during warm-up or errors. Experimental.

<!-- CARROT:AUTO:BEGIN CarrotCruiseMode -->
<!-- CARROT:AUTO:SOURCE facts="49d7ea2116f8bab6c036c2625d71b61d3368a2292fefaf19889ab345f3868d01" semantic="cdeddbf414e4aebceab04c6327b9d1defe896bcf20e43f439a74e86c712e0ae4" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `3`
- **Step:** `1`
- **Menu:** Driving \> Cruise & Gap \> Carrot Cruise
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotCruiseMode -->

<!-- CARROT:MANUAL:BEGIN CarrotCruiseMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CarrotCruiseMode -->

<!-- CARROT:SETTING:END CarrotCruiseMode -->
