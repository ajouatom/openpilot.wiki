<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_DM" param="DisableDM" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# DisableDM

**Menu:** Vehicle & Hardware \> Driver Monitor

---

<!-- CARROT:SETTING:BEGIN DisableDM -->
<a id="DisableDM"></a>

## DisableDM

`DisableDM`

1.DisableDM, 2: +EnableWebRTC, Reboot required

<!-- CARROT:AUTO:BEGIN DisableDM -->
<!-- CARROT:AUTO:SOURCE facts="1b821b461c13399d3e3f358cb98093d79e44ec37507aee2f6107d9b6dfa93551" semantic="01be168759120494134c6fcbf47719de0a22867923aadc8ae784fddaaf5ef479" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `2`
- **Step:** `1`
- **Menu:** Vehicle & Hardware \> Driver Monitor
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END DisableDM -->

<!-- CARROT:MANUAL:BEGIN DisableDM -->
<!-- CARROT:REVIEW reviewed-for="01be168759120494134c6fcbf47719de0a22867923aadc8ae784fddaaf5ef479" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

- `0` — Runs driver monitoring normally.
- `1` — Disables driver monitoring.
- `2` — Disables driver monitoring and enables the WebRTC-related configuration.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Change this while parked, then verify driver monitoring and vehicle warning states on the next drive.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="IMPORTANT" -->
> [!IMPORTANT]
> This changes the driver-monitoring process configuration and applies after a device reboot.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END DisableDM -->

<!-- CARROT:SETTING:END DisableDM -->
