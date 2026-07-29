<!-- CARROT:GENERATED schema="1" locale="en" group="HUD_SCREEN" param="ClusterHudScreenMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# External HUD Screen Mode(0)

**Menu:** Display \> External HUD \> Screen & Camera

---

<!-- CARROT:SETTING:BEGIN ClusterHudScreenMode -->
<a id="ClusterHudScreenMode"></a>

## External HUD Screen Mode(0)

`ClusterHudScreenMode`

0: Default 1: Debug 2: Debug (system) 3: Debug (graph1) 4: Debug (graph2) 5: Driving Report

<!-- CARROT:AUTO:BEGIN ClusterHudScreenMode -->
<!-- CARROT:AUTO:SOURCE facts="d55d3d29f1e3cc0c3b01bdbb60c948728a0a9acb55f80c551a70a32e5dfbcef6" semantic="cc1a045313b4ba0726d1721ef6e4477364092818edc300f2d634824c1b8f82c3" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** `0`
- **Range:** `0` ~ `5`
- **Step:** `1`
- **Menu:** Display \> External HUD \> Screen & Camera
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHudScreenMode -->

<!-- CARROT:MANUAL:BEGIN ClusterHudScreenMode -->
<!-- CARROT:REVIEW reviewed-for="93290ce569ab7330236bf41bf9a88af5f1d79cdd169e593b27349d018798c5b1" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

- `0` — Default screen
- `1` — General debug screen
- `2` — System debug screen
- `3`, `4` — Graph debug screens 1 and 2
- `5` — Navigation debug screen
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Choose a mode while checking display latency, clarity, and CPU use on the external HUD.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END ClusterHudScreenMode -->

<!-- CARROT:SETTING:END ClusterHudScreenMode -->
