<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_TBT" param="VehicleNaviAtcPreLaneChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# vNAVI ATC 分岔提前变道

**菜单:** ATC · 自动转向 \> 原车导航 ATC \> TBT · ATC 联动

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcPreLaneChange -->
<a id="VehicleNaviAtcPreLaneChange"></a>

## vNAVI ATC 分岔提前变道

`VehicleNaviAtcPreLaneChange`

默认关闭。在高速公路分岔前2公里内逐条向目标方向变道。市区转弯准备限于500米内，且需已验证的当前及总车道信息（目前为EV4）。也启用左侧ATC自动变道。左右两侧均需新鲜车辆及车道数据、已知虚线、前方间距、后侧信息及持续确认；缺少信息则不开始。

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcPreLaneChange -->
<!-- CARROT:AUTO:SOURCE facts="1d4f4314b36aeecea4ef6b4e4c1a232953c322549fdbd80ed2630037cb005647" semantic="d13f8b9c981798b57e5011696ef5e0310aaa88bad5b228968fad8f708a2bfd00" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** ATC · 自动转向 \> 原车导航 ATC \> TBT · ATC 联动
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcPreLaneChange -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcPreLaneChange -->
<!-- CARROT:REVIEW reviewed-for="d13f8b9c981798b57e5011696ef5e0310aaa88bad5b228968fad8f708a2bfd00" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

在高速公路分岔前2公里内逐条向目标方向变道。市区转弯准备限于500米内，且需已验证的当前及总车道信息（目前为EV4）。也启用左侧ATC自动变道。左右两侧均需新鲜车辆及车道数据、已知虚线、前方间距、后侧信息及持续确认；缺少信息则不开始。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

启用vNAVI路线驾驶和原车专用设置后生效，否则采用共享Carrot ATC设置。更改后请核对导航提示及实际行为。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

实车CAN接收与实际驾驶验证仍需分别检查。 [参考](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/lane-change.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcPreLaneChange -->

<!-- CARROT:SETTING:END VehicleNaviAtcPreLaneChange -->
