<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_CARROT" param="CarrotCruiseMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Carrot Cruise Mode

**Menu:** Driving \> Cruise & Gap \> Carrot Cruise

---

<!-- CARROT:SETTING:BEGIN CarrotCruiseMode -->
<a id="CarrotCruiseMode"></a>

## Carrot Cruise Mode

`CarrotCruiseMode`

Parallax while Carrot Cruise is active 0: Standard 1: Acceleration and braking only 2: Acceleration, braking and steering 3: Off at startup. Tap LFA (button mode 2) to toggle PX READY. While ready and cruising, use both axes at signal stops and near guided turns or forks. Modes 1–3 send microphone features to Jetson over USB. Works without audio. Select Springbock and reboot both the comma and Jetson. Internet required for first setup. Standard control during warm-up or errors. Experimental.

<!-- CARROT:AUTO:BEGIN CarrotCruiseMode -->
<!-- CARROT:AUTO:SOURCE facts="5c1fa3c275328e0eb819060f754cf08e1de118bb792df1e03d2db6752a8de4bb" semantic="619543948ea39c8a1acbcc631e8edf5d0be18d413bc76e9bf5ecfeab27e1c156" review="needs_review" -->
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
