<!-- CARROT:GENERATED schema="1" locale="en" group="HUD_BASIC" param="ClusterHud" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# External HUD Display(0)

**Menu:** Display \> External HUD \> Basic

---

<!-- CARROT:SETTING:BEGIN ClusterHud -->
<a id="ClusterHud"></a>

## External HUD Display(0)

`ClusterHud`

0: Off 1: TURZX 9.2 inch USB output is fixed at 10 FPS, switching to 5 FPS while the eGPU is active. CPU placement and priority are managed automatically.

<!-- CARROT:AUTO:BEGIN ClusterHud -->
<!-- CARROT:AUTO:SOURCE facts="8f5d2e7ed328d245af0cbaf268cb446acbabb165f90f6c29e46af5d2280a5d17" semantic="dfee0b9d5f62c3b5657fadea6458cee767d675297c12b99b5cb6ca8b2ecac8bc" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Display \> External HUD \> Basic
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHud -->

<!-- CARROT:MANUAL:BEGIN ClusterHud -->
<!-- CARROT:REVIEW reviewed-for="39343ea5ad224b800240392ab849b51d1c3a78add12bc265ca290a027d6f8150" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The selected value changes behavior as follows.

- `0` — Off
- `1` — TURZX 9.2 inch
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Change this with the external HUD connected, then verify orientation, brightness, and map connection.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END ClusterHud -->

<!-- CARROT:SETTING:END ClusterHud -->
