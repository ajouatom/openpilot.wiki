<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_CARROT" param="CarrotCruiseMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Carrot Cruise Mode

**Menu:** Driving \> Cruise & Gap \> Carrot Cruise

---

<!-- CARROT:SETTING:BEGIN CarrotCruiseMode -->
<a id="CarrotCruiseMode"></a>

## Carrot Cruise Mode

`CarrotCruiseMode`

When to use Parallax 0: Standard control 1: Speed only 2: Speed and steering 3: Automatic selection, off at startup For mode 3, set LFA Button Mode to 2. Tap and release LFA to arm or disarm. Engage regular cruise separately. On comma four, gray Carrot means standby and green means active. CarrotPilot must control speed and a condition such as a signal stop, intersection crossing or guided turn must apply. Modes 1–3 require Jetson Springbock or NOO v8. Connect to the internet and restart both devices after setup. Microphone features travel over USB when available. Experimental.

<!-- CARROT:AUTO:BEGIN CarrotCruiseMode -->
<!-- CARROT:AUTO:SOURCE facts="d5691f11c3abc27f977d9009b4930fd80f9260c98597795339bc79d866fc12e5" semantic="84302b7c30102e949940f1003fedd10c04a8d3861013ff3f1b3f8f943dd24e80" review="needs_review" -->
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
