<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_CARROT" param="CarrotCruiseMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Carrot Cruise Mode

**Menu:** Driving \> Cruise & Gap \> Carrot Cruise

---

<!-- CARROT:SETTING:BEGIN CarrotCruiseMode -->
<a id="CarrotCruiseMode"></a>

## Carrot Cruise Mode

`CarrotCruiseMode`

Parallax while Carrot Cruise is active 0: Standard 1: Acceleration and braking only 2: Acceleration, braking and steering 3: Automatic acceleration, braking and steering during signal stops and near guided turns or forks while cruise is engaged Select Springbock and reboot both the comma and Jetson. Internet required for first setup. Standard control during warm-up or errors. Experimental.

<!-- CARROT:AUTO:BEGIN CarrotCruiseMode -->
<!-- CARROT:AUTO:SOURCE facts="95076238ef5301e876699722be17f4d1dcc3d4bfd6b67595f107e7e38cec4b47" semantic="f51e92e08aee708d0103665d0317c19b8fcbd7bd8cf1195c541d31e9571baf89" review="needs_review" -->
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
