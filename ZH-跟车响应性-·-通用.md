<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 跟车响应性 · 通用

**菜单:** 驾驶控制 \> 巡航与车距 \> 车距

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## 跟车响应性 · 通用

`LeadAccelResponse`

0: 不增强加速 1–5: 值越大，跟车响应越快 经济模式最高 2，安全、普通和高速模式保留所选等级。

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="2d0be3f9c0accbe1e66f39de8dac676e4d7e8277d759d1c86c2e7f4339d93af1" semantic="70336c8ba64d5c4e9a26ab98144a6d12657a9fbbfac91488fd2370cc9fc12748" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 0 从容跟随 (`0`)
- **范围:** 0 从容跟随 (`0`) ~ 5 最大跟随（测试） (`5`)
- **步长:** `1`
- **选项:** `0` 0 从容跟随, `1` 1 最柔和, `2` 2 平缓跟随, `3` 3 均衡跟随, `4` 4 快速跟随, `5` 5 最大跟随（测试）
- **菜单:** 驾驶控制 \> 巡航与车距 \> 车距
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadAccelResponse -->

<!-- CARROT:MANUAL:BEGIN LeadAccelResponse -->
<!-- CARROT:REVIEW reviewed-for="70336c8ba64d5c4e9a26ab98144a6d12657a9fbbfac91488fd2370cc9fc12748" reviewed-at="2026-12-22T00:49:08.235899+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

应用于选择使用通用值的巡航车距级别。级别越低恢复越从容，越高跟随越快，同时调整加速增强和额外车距恢复。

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

所有响应级别均基于速度倍率和驾驶模式修正后的TF。已移除4～5级跳过速度TF的特例。保留必要制动及现有加速限制。
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END LeadAccelResponse -->

<!-- CARROT:SETTING:END LeadAccelResponse -->
