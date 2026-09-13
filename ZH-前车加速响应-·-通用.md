<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 前车加速响应 · 通用

**菜单:** 驾驶控制 \> 巡航与车距 \> 车距

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## 前车加速响应 · 通用

`LeadAccelResponse`

车距级别选择使用通用值时应用。级别越低越从容，越高响应越快。0关闭加速增强，5为最大响应。所有响应级别均应用速度TF。 先确定通用值或车距专用值，再应用模式限制：节能最高2，安全最高3，普通和高速保留所选值。较低值和0不会提高，也不会改写保存的设置。

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="e3d22afc6be54fb1fabc13f3fa203c55af56da4a4d77461dbb623cae23fdd025" semantic="642da0e45e37822a53a84280a2fa8db34ece932cf62dd49a24ca1d9ba737377a" review="current" -->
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
<!-- CARROT:REVIEW reviewed-for="642da0e45e37822a53a84280a2fa8db34ece932cf62dd49a24ca1d9ba737377a" reviewed-at="2026-09-13T10:16:28.802623+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

应用于选择使用通用值的巡航车距级别。级别越低恢复越从容，越高跟随越快，同时调整加速增强和额外车距恢复。

确定通用值或车距专用响应后，节能最高2，安全最高3。普通和高速保留所选值，不提高较低值和0，也不改写保存值。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

所有响应级别均基于速度倍率和驾驶模式修正后的TF。已移除4～5级跳过速度TF的特例。保留必要制动及现有加速限制。
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END LeadAccelResponse -->

<!-- CARROT:SETTING:END LeadAccelResponse -->
