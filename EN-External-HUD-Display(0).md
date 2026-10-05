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
<!-- CARROT:REVIEW reviewed-for="81970d96f2b12ad26616ab2660a22c01a8a3907169656f1ddba0f72849732f59" reviewed-at="2026-10-06T07:36:55+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Switches the HUD attached directly to the device USB port on or off. A HUD attached to Jetson starts automatically regardless of this setting.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

The display normally turns off with ignition. Use an always-on HUD Debug mode for offroad output; brightness and layout still use the existing HUD settings.

The Jetson HUD shows Jetson temperature and warns near its configured thermal limits. Check the fan and ventilation when warned.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END ClusterHud -->

<!-- CARROT:SETTING:END ClusterHud -->
