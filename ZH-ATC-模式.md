<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_TBT" param="VehicleNaviAtcMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC 模式

**菜单:** ATC · 自动转向 \> 原车导航 ATC \> TBT · ATC 联动

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcMode -->
<a id="VehicleNaviAtcMode"></a>

## ATC 模式

`VehicleNaviAtcMode`

0: 关闭，1: 变道/转弯，2: 变道/转弯+速度，3: 速度。右转前自动变道距离在详细设置中调整，0米关闭，仅在模式1或2下工作。

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcMode -->
<!-- CARROT:AUTO:SOURCE facts="d615891cfc0a139909afff78e2b83cc1c1c53ff4613097c8d40cdec6e891bc18" semantic="a3105cd4cb4a10cceb09c3b58188ae6caae49c33a47a277bfc79bdf0a8ec1199" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `0`
- **范围:** `0` ~ `3`
- **步长:** `1`
- **菜单:** ATC · 自动转向 \> 原车导航 ATC \> TBT · ATC 联动
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcMode -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcMode -->
<!-- CARROT:REVIEW reviewed-for="a3105cd4cb4a10cceb09c3b58188ae6caae49c33a47a277bfc79bdf0a8ec1199" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

0: 关闭，1: 变道/转弯，2: 变道/转弯+速度，3: 速度。右转前自动变道距离在详细设置中调整，0米关闭，仅在模式1或2下工作。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

启用vNAVI路线驾驶和原车专用设置后生效，否则采用共享Carrot ATC设置。更改后请核对导航提示及实际行为。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

实车CAN接收与实际驾驶验证仍需分别检查。 [参考](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcMode -->

<!-- CARROT:SETTING:END VehicleNaviAtcMode -->
