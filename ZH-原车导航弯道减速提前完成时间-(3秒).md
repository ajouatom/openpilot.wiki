<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_CURVE" param="VehicleNaviCurveCtrlEnd" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 原车导航弯道减速提前完成时间 (3秒)

**菜单:** 驾驶控制 \> 原车导航 (vNAVI) \> 弯道·匝道·分流

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveCtrlEnd -->
<a id="VehicleNaviCurveCtrlEnd"></a>

## 原车导航弯道减速提前完成时间 (3秒)

`VehicleNaviCurveCtrlEnd`

到达弯道前提前几秒完成减速。值越大，完成越早。

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveCtrlEnd -->
<!-- CARROT:AUTO:SOURCE facts="dcc3a06e27cd9fb411e56ebafa8d5e198df5e4b7ca71e310db34cffc9b8868c3" semantic="885467ab3f081bcc84fde4172ea3593aca09e20a61d6da1d4a04d4967f0522f0" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `3`
- **范围:** `0` ~ `10`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 原车导航 (vNAVI) \> 弯道·匝道·分流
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
