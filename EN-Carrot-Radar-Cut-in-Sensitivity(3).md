<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_RADAR" param="CarrotRadarCutInSensitivity" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Carrot Radar Cut-in Sensitivity(3)

**Menu:** Vehicle & Hardware \> Radar

---

<!-- CARROT:SETTING:BEGIN CarrotRadarCutInSensitivity -->
<a id="CarrotRadarCutInSensitivity"></a>

## Carrot Radar Cut-in Sensitivity(3)

`CarrotRadarCutInSensitivity`

Carrot Radar cut-in sensitivity. 0: disabled, 1: insensitive, 2: slightly insensitive, 3: normal (current behavior), 4: sensitive, 5: very sensitive. It does not affect the Enable Corner Radar setting. End the current drive, then restart the vehicle or reboot the device after changing this setting.

<!-- CARROT:AUTO:BEGIN CarrotRadarCutInSensitivity -->
<!-- CARROT:AUTO:SOURCE facts="afa98b871bfda027cda5eb02bd38beeacd0c8c3a332023f66537b9d29b12c0a8" semantic="99d0faf15de6b15a98d03e49cf730bcd9aa4d622802201b342999e3bf0d98ea3" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** Normal (`3`)
- **Range:** Disabled (`0`) ~ Very sensitive (`5`)
- **Step:** `1`
- **Options:** `0` Disabled, `1` Insensitive, `2` Slightly insensitive, `3` Normal, `4` Sensitive, `5` Very sensitive
- **Menu:** Vehicle & Hardware \> Radar
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotRadarCutInSensitivity -->

<!-- CARROT:MANUAL:BEGIN CarrotRadarCutInSensitivity -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CarrotRadarCutInSensitivity -->

<!-- CARROT:SETTING:END CarrotRadarCutInSensitivity -->
