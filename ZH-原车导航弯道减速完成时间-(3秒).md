<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CURVE" param="VehicleNaviCurveCtrlEnd" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 原车导航弯道减速完成时间 (3秒)

**菜单:** 驾驶控制 \> 速度与减速 \> 弯道与转弯

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveCtrlEnd -->
<a id="VehicleNaviCurveCtrlEnd"></a>

## 原车导航弯道减速完成时间 (3秒)

`VehicleNaviCurveCtrlEnd`

设置在 0x4BA 曲率点前多少秒达到目标速度。数值越小，减速越晚。

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveCtrlEnd -->
<!-- CARROT:AUTO:SOURCE facts="8e35acdaa492bba3e0a8a4c761f17f86762d42ae999f7a71abcff083963d2423" semantic="4650a07ce3804bdf76b4ed69bafc351a812a9a1e2e1a64f1db4aa3b22e54b9db" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `3s`
- **范围:** `0s` ~ `10s`
- **步长:** `1`
- **显示单位:** `s`
- **菜单:** 驾驶控制 \> 速度与减速 \> 弯道与转弯
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCurveCtrlEnd -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCurveCtrlEnd -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviCurveCtrlEnd -->

<!-- CARROT:SETTING:END VehicleNaviCurveCtrlEnd -->
