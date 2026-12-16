<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_CANFD" param="CcncTrafficBackground" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# CCNC 仪表信号灯背景

**菜单:** 车辆与硬件 \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CcncTrafficBackground -->
<a id="CcncTrafficBackground"></a>

## CCNC 仪表信号灯背景

`CcncTrafficBackground`

CCNC 仪表背景跟随信号灯变色。 红色: 检测期间 绿色: 变绿后 2 秒

<!-- CARROT:AUTO:BEGIN CcncTrafficBackground -->
<!-- CARROT:AUTO:SOURCE facts="78d1922892337677f5c7c40876568bf07403f367246fffa885fed7a10ecac816" semantic="931f6e853bb0f727ff24c2e3621a2674e4cfd7e9fcb0031b09af945c48511fda" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 车辆与硬件 \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CcncTrafficBackground -->

<!-- CARROT:MANUAL:BEGIN CcncTrafficBackground -->
<!-- CARROT:REVIEW reviewed-for="a384d27d552cb1006f160c4f53c1c2198356bc1f61e0b307e0a7710e03354404" reviewed-at="2026-11-16T08:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

开启后检测到红灯时显示红色仪表背景, 转绿后显示绿色2秒。关闭后使用原有背景选择。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

适用于摄像头SCC CAN-FD和openpilot纵向控制, 根据当前Carrot信号灯状态显示。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CcncTrafficBackground -->

<!-- CARROT:SETTING:END CcncTrafficBackground -->
