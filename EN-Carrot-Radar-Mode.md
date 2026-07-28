<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_RADAR" param="CarrotRadarMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Carrot Radar Mode

**Menu:** Vehicle & Hardware \> Radar

---

<!-- CARROT:SETTING:BEGIN CarrotRadarMode -->
<a id="CarrotRadarMode"></a>

## Carrot Radar Mode

`CarrotRadarMode`

When enabled, continuously tracks vehicles with the front and corner radars to detect cut-ins, then uses Carrot Radar's new method of matching camera and radar information to select the vehicle ahead. On vehicles with neither corner-radar nor radar-track support, it behaves the same as the existing mode. This can change acceleration and braking, so use it only on a validated vehicle. End the current drive, then restart the vehicle or reboot the device after changing this setting.

<!-- CARROT:AUTO:BEGIN CarrotRadarMode -->
<!-- CARROT:AUTO:SOURCE facts="139626d5cf4b06b0f1ef35f887a0c2d1064ddc9aebffaa79cf9be3957a280937" semantic="9661db6bf89f3c2ba20eaffcf435ba6d8b1d0541244a5c1fe6c25c6415955202" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Vehicle & Hardware \> Radar
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotRadarMode -->

<!-- CARROT:MANUAL:BEGIN CarrotRadarMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CarrotRadarMode -->

<!-- CARROT:SETTING:END CarrotRadarMode -->
