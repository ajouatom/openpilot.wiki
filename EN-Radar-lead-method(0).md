<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_RADAR" param="RadarLeadModelMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Radar lead method(0)

**Menu:** Vehicle & Hardware \> Radar

---

<!-- CARROT:SETTING:BEGIN RadarLeadModelMode -->
<a id="RadarLeadModelMode"></a>

## Radar lead method(0)

`RadarLeadModelMode`

0: Legacy 1: Independent hybrid (vision-radar leadOne + model cut-in/external; applied after an ignition cycle or device reboot)

<!-- CARROT:AUTO:BEGIN RadarLeadModelMode -->
<!-- CARROT:AUTO:SOURCE facts="81a91f3a57ce89c704277ac8cc69a3d5cf2f1d530ac0acdb7b50bf66ea7fd8ac" semantic="1f9b7556d4729d7847722784b52db983f43cb24126f6edfe4aa0602c07218b05" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Vehicle & Hardware \> Radar
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END RadarLeadModelMode -->

<!-- CARROT:MANUAL:BEGIN RadarLeadModelMode -->
<!-- CARROT:REVIEW reviewed-for="1f9b7556d4729d7847722784b52db983f43cb24126f6edfe4aa0602c07218b05" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The selected value changes behavior as follows.

- `0` — Legacy
- `1` — Independent hybrid (vision-radar leadOne + model cut-in/external; applied after an ignition cycle or device reboot)
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

On a supported radar configuration, change one item at a time and verify detection and tracking under the same lead and cut-in conditions.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="IMPORTANT" -->
> [!IMPORTANT]
> The change applies after an ignition cycle or device reboot.
<!-- CARROT:NOTICE:END -->

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/radar.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END RadarLeadModelMode -->

<!-- CARROT:SETTING:END RadarLeadModelMode -->
