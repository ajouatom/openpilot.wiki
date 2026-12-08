<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CURVE" param="VehicleNaviCurveCtrlEnd" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 原车导航弯道减速提前完成时间 (3秒)

**菜单:** 驾驶控制 \> 速度与减速 \> 弯道与转弯

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveCtrlEnd -->
<a id="VehicleNaviCurveCtrlEnd"></a>

## 原车导航弯道减速提前完成时间 (3秒)

`VehicleNaviCurveCtrlEnd`

在到达弯道点前完成减速至目标速度的提前时间。数值越高越早完成，与摄像头减速提前时间独立。

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveCtrlEnd -->
<!-- CARROT:AUTO:SOURCE facts="0c93cf325474d8f19b3a39c48eb8e9e0e7aa072cc9496c07fa61b6177387af08" semantic="7c5f3d2cce67d600548d092cac14e0ee32567c9cb7f9947adbe038aad336a3c8" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `3`
- **范围:** `0` ~ `10`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 速度与减速 \> 弯道与转弯
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCurveCtrlEnd -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCurveCtrlEnd -->
<!-- CARROT:REVIEW reviewed-for="7c5f3d2cce67d600548d092cac14e0ee32567c9cb7f9947adbe038aad336a3c8" reviewed-at="2026-11-27T03:38:19Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

数值越高，计划在弯道前越早达到目标速度；越低则越靠近弯道。0表示不增加时间余量。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

用于调整弯道减速完成时点；实际减速也受当前速度和导航减速率影响。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

此设置与测速摄像头减速完成时间独立。
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END VehicleNaviCurveCtrlEnd -->

<!-- CARROT:SETTING:END VehicleNaviCurveCtrlEnd -->
