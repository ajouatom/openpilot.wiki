<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_GAP" param="LeadAccelResponseTF3" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# TF3 前车加速响应

**菜单:** 驾驶控制 \> 巡航与车距 \> 车距

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponseTF3 -->
<a id="LeadAccelResponseTF3"></a>

## TF3 前车加速响应

`LeadAccelResponseTF3`

巡航车距3级的前车加速响应。-1使用通用值，0～5仅应用于此车距级别。可设置相同的基本TF和不同的响应。

<!-- CARROT:AUTO:BEGIN LeadAccelResponseTF3 -->
<!-- CARROT:AUTO:SOURCE facts="661fbcbc8dd826b3b25ce42c5cf824856e06316a1e3ea2f008f2350c4e6a831f" semantic="3097881019dcb7461c0d22bb2353a809484c5989c72b73cfd604291c953abb3f" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 使用通用值 (`-1`)
- **范围:** 使用通用值 (`-1`) ~ 5 最大跟随（测试） (`5`)
- **步长:** `1`
- **选项:** `-1` 使用通用值, `0` 0 从容跟随, `1` 1 最柔和, `2` 2 平缓跟随, `3` 3 均衡跟随, `4` 4 快速跟随, `5` 5 最大跟随（测试）
- **菜单:** 驾驶控制 \> 巡航与车距 \> 车距
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadAccelResponseTF3 -->

<!-- CARROT:MANUAL:BEGIN LeadAccelResponseTF3 -->
<!-- CARROT:REVIEW reviewed-for="3097881019dcb7461c0d22bb2353a809484c5989c72b73cfd604291c953abb3f" reviewed-at="2026-09-13T08:45:37.358542+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

巡航车距3级使用通用响应或单独设置。级别越高跟随越快，越低恢复车距越从容。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

两个车距级别可使用相同基本TF和不同响应。加速增强与额外车距恢复使用同一响应值，并保留速度TF倍率。
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END LeadAccelResponseTF3 -->

<!-- CARROT:SETTING:END LeadAccelResponseTF3 -->
