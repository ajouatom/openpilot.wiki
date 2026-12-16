<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_AUX" param="SpeedFromPCM" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 来自 PCM 的速度 (原厂 SCC)

**菜单:** 车辆与硬件 \> 车辆辅助

---

<!-- CARROT:SETTING:BEGIN SpeedFromPCM -->
<a id="SpeedFromPCM"></a>

## 来自 PCM 的速度 (原厂 SCC)

`SpeedFromPCM`

0: 弯道、摄像头减速和纵向控制 1: 原车设定车速，关闭自动按键 2: 弯道和摄像头减速 3: 本田、丰田模式（丰田和雷克萨斯沿用原车设定车速）

<!-- CARROT:AUTO:BEGIN SpeedFromPCM -->
<!-- CARROT:AUTO:SOURCE facts="119de257b1d39dab070a15781890dac1265cb836c623ef683f8be312e62125e9" semantic="2d87cdfe684853ea3e43c21adb112f0f6438130f7bdb505c94f70f0d2796cee3" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `2`
- **范围:** `0` ~ `3`
- **步长:** `1`
- **菜单:** 车辆与硬件 \> 车辆辅助
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END SpeedFromPCM -->

<!-- CARROT:MANUAL:BEGIN SpeedFromPCM -->
<!-- CARROT:REVIEW reviewed-for="826f2d40ddf5f91d56d0f427bee488abab5c3cb4e0d0c3487843d985b45560cc" reviewed-at="2026-10-09T18:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### ??

丰田/雷克萨斯的 `3` 使用原厂 SET/RES 设定速度作为基本控制目标，并显示原厂仪表设定速度。`1` 也使用原厂设定速度；`0` 和 `2` 保留现有 Carrot 速度选择。本田的 `3` 行为不变。此设置本身不切换纵向控制器或雷达可用性。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END SpeedFromPCM -->

<!-- CARROT:SETTING:END SpeedFromPCM -->
