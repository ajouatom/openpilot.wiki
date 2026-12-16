<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_CANFD" param="CcncClusterDisplay" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# CCNC cluster stock-style display

**Menu:** Vehicle & Hardware \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CcncClusterDisplay -->
<a id="CcncClusterDisplay"></a>

## CCNC cluster stock-style display

`CcncClusterDisplay`

Show lane lines, steering status, following gap and alerts in the stock CCNC style. Available items vary by vehicle.

<!-- CARROT:AUTO:BEGIN CcncClusterDisplay -->
<!-- CARROT:AUTO:SOURCE facts="3b743ff659ddd98ee4696ad088d389d52eb8511cf6fab224f80190413c53b145" semantic="056f0f091ae1c9f01d86c440eaa47f827961d6f11e69cd47b837ff145a617ea9" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Vehicle & Hardware \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CcncClusterDisplay -->

<!-- CARROT:MANUAL:BEGIN CcncClusterDisplay -->
<!-- CARROT:REVIEW reviewed-for="51f05ac1b11c155f7bc0190c1fc950a3b08c18761a77b6a68f9ed9e16b394137" reviewed-at="2026-11-16T08:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Enabling this shows lane visibility, steering state, target-gap rings, engagement messages and selected alerts on the CCNC cluster. Dashed lines and the HDP icon follow the supported-car lists.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

This applies to camera-SCC CAN-FD with openpilot longitudinal control and requires received stock cluster frames.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CcncClusterDisplay -->

<!-- CARROT:SETTING:END CcncClusterDisplay -->
