<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_GAP" param="LeadAccelResponseTF1" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# TF1 跟车响应性

**菜单:** 驾驶控制 \> 巡航与车距 \> 车距

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponseTF1 -->
<a id="LeadAccelResponseTF1"></a>

## TF1 跟车响应性

`LeadAccelResponseTF1`

-1: 使用通用值 0–5: 仅对第 1 档生效。值越大，跟车响应越快。

<!-- CARROT:AUTO:BEGIN LeadAccelResponseTF1 -->
<!-- CARROT:AUTO:SOURCE facts="958bb78bd4f5f3d5d1966714d3f10f4ec5a60f0974088a6ae4dcf2fdf120eaa2" semantic="48504bfde3cbd3b692701ba4c961d428a5251c6c2b42394c01127c19216242b0" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 使用通用值 (`-1`)
- **范围:** 使用通用值 (`-1`) ~ 5 最大跟随（测试） (`5`)
- **步长:** `1`
- **选项:** `-1` 使用通用值, `0` 0 从容跟随, `1` 1 最柔和, `2` 2 平缓跟随, `3` 3 均衡跟随, `4` 4 快速跟随, `5` 5 最大跟随（测试）
- **菜单:** 驾驶控制 \> 巡航与车距 \> 车距
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadAccelResponseTF1 -->

<!-- CARROT:MANUAL:BEGIN LeadAccelResponseTF1 -->
<!-- CARROT:REVIEW reviewed-for="48504bfde3cbd3b692701ba4c961d428a5251c6c2b42394c01127c19216242b0" reviewed-at="2026-12-22T00:49:08.201464+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

巡航车距1级使用通用响应或单独设置。级别越高跟随越快，越低恢复车距越从容。

确定通用值或车距专用响应后，节能最高2。安全、普通和高速保留所选值，不提高较低值和0，也不改写保存值。

0～4级的额外余量保持受距离范围限制。基准D为车速×基本TF＋设定停车距离，不包括额外余量。

- 不超过1.2D：使用现有保持与回收条件。
- 1.2D至1.5D：逐步降低保持余量和补充速度，并放宽低速回收限制。
- 达到1.5D：即使前车正在远离或已经停止，也按所选级别的速度回收余量。

不会立即清空余量或直接增加加速度。基本TF、停车距离、制动限制及5级不增加额外余量的规则保持不变。
车距1级且响应为5时，持续低速跟随同一辆前车且有足够余量时，舒适跟车目标最多缩短0.5米。停车后该调整停用，仍保留信号灯起步限制。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

两个车距级别可使用相同基本TF和不同响应。加速增强与额外车距恢复使用同一响应值，并保留速度TF倍率。
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END LeadAccelResponseTF1 -->

<!-- CARROT:SETTING:END LeadAccelResponseTF1 -->
