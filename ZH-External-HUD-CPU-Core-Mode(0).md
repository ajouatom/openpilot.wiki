<!-- CARROT:GENERATED schema="1" locale="zh" group="HUD_PERF" param="ClusterHudCoreMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# External HUD CPU Core Mode(0)

**菜单:** 显示 \> 外部HUD \> 性能·调试

---

<!-- CARROT:SETTING:BEGIN ClusterHudCoreMode -->
<a id="ClusterHudCoreMode"></a>

## External HUD CPU Core Mode(0)

`ClusterHudCoreMode`

0: cores 1,2,3,4 1: all cores Changing this restarts the cluster HUD process. The HUD uses normal scheduling so realtime sensor and control work takes precedence.

<!-- CARROT:AUTO:BEGIN ClusterHudCoreMode -->
<!-- CARROT:AUTO:SOURCE facts="d5107f398ffa23cec7b353ebd6a373d8a27d91c0e7d7896ce6d26c594013d986" semantic="e2282331c8fec85b2699c2c283020902126c28657bf2f4d09b1279de13b6eec9" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 显示 \> 外部HUD \> 性能·调试
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHudCoreMode -->

<!-- CARROT:MANUAL:BEGIN ClusterHudCoreMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterHudCoreMode -->

<!-- CARROT:SETTING:END ClusterHudCoreMode -->
