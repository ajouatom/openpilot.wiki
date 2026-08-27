<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CURVE" param="VehicleNaviCurveControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 原车导航弯道减速

**菜单:** 驾驶控制 \> 速度与减速 \> 弯道与转弯

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveControl -->
<a id="VehicleNaviCurveControl"></a>

## 原车导航弯道减速

`VehicleNaviCurveControl`

使用原车导航 CAN 的 0x4BA 前方曲率信息进行弯道自动减速。该功能仍处于实验阶段，仅建议在已验证车辆上启用。

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveControl -->
<!-- CARROT:AUTO:SOURCE facts="120971cf13d824bc70696f6c87518057abe858bedaa7ddbfb36a31c904229bab" semantic="544b6b0c1b44279e7382c7467e16554556b357f329178de606b48aad1178fd7e" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 速度与减速 \> 弯道与转弯
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCurveControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCurveControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviCurveControl -->

<!-- CARROT:SETTING:END VehicleNaviCurveControl -->
