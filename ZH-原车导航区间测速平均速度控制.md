<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_CAMERA" param="VehicleNaviSectionAvgControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 原车导航区间测速平均速度控制

**菜单:** 驾驶控制 \> 原车导航 (vNAVI) \> 测速·区间·学区

---

<!-- CARROT:SETTING:BEGIN VehicleNaviSectionAvgControl -->
<a id="VehicleNaviSectionAvgControl"></a>

## 原车导航区间测速平均速度控制

`VehicleNaviSectionAvgControl`

仅在外部导航未连接时生效。区间限速乘以安全系数作为目标平均速度。低于目标速度行驶积累的时间可自动用于提高车速，最高不超过巡航设定速度。余量用尽后恢复区间上限，离开区间时重置计算。巡航按键和油门保持原有操作。起点、中间及终点摄像头仍应用点位减速。

<!-- CARROT:AUTO:BEGIN VehicleNaviSectionAvgControl -->
<!-- CARROT:AUTO:SOURCE facts="aa3146500a9f3a9a94e3f71bd8f5d5b19b79795ef1894caca4c3a5349348387a" semantic="f92e02f1453bb5f67d0ed5bd91b502a028d80f4bf726eb3f6b635e25b42a445e" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 原车导航 (vNAVI) \> 测速·区间·学区
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviSectionAvgControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviSectionAvgControl -->
<!-- CARROT:REVIEW reviewed-for="f92e02f1453bb5f67d0ed5bd91b502a028d80f4bf726eb3f6b635e25b42a445e" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

仅在外部导航未连接时生效。区间限速乘以安全系数作为目标平均速度。低于目标速度行驶积累的时间可自动用于提高车速，最高不超过巡航设定速度。余量用尽后恢复区间上限，离开区间时重置计算。巡航按键和油门保持原有操作。起点、中间及终点摄像头仍应用点位减速。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

请同时检查相关上级设置及导航状态。开启后先核对方向、距离和目标速度；行为不符预期时关闭。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

实车CAN接收与实际驾驶验证仍需分别检查。 [参考](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviSectionAvgControl -->

<!-- CARROT:SETTING:END VehicleNaviSectionAvgControl -->
