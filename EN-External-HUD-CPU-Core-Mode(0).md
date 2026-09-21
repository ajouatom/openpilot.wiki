<!-- CARROT:GENERATED schema="1" locale="en" group="HUD_PERF" param="ClusterHudCoreMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# External HUD CPU Core Mode(0)

**Menu:** Display \> External HUD \> Performance & Debug

---

<!-- CARROT:SETTING:BEGIN ClusterHudCoreMode -->
<a id="ClusterHudCoreMode"></a>

## External HUD CPU Core Mode(0)

`ClusterHudCoreMode`

0: cores 1,2,3,4 1: all cores Changing this restarts the cluster HUD process. The HUD uses normal scheduling so realtime sensor and control work takes precedence.

<!-- CARROT:AUTO:BEGIN ClusterHudCoreMode -->
<!-- CARROT:AUTO:SOURCE facts="0819629c3f7ff81aa2f3dfd94b65a70f7542b661f721da9a843adff22b4dc0d6" semantic="e2282331c8fec85b2699c2c283020902126c28657bf2f4d09b1279de13b6eec9" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Display \> External HUD \> Performance & Debug
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHudCoreMode -->

<!-- CARROT:MANUAL:BEGIN ClusterHudCoreMode -->
<!-- CARROT:REVIEW reviewed-for="8484af2a71f2d292d50e1fea91dc166bc5b8df67910e79db6097cbc7069ae031" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The selected value changes behavior as follows.

- `0` — cores 1,2,3,4
- `1` — all cores / Changing this restarts the cluster HUD process
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Change one item at a time only for diagnosis and verify external-HUD frame stability and system load.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="IMPORTANT" -->
> [!IMPORTANT]
> Changing this automatically restarts the cluster HUD process.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END ClusterHudCoreMode -->

<!-- CARROT:SETTING:END ClusterHudCoreMode -->
