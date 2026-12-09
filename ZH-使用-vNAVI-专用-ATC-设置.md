<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_SETTINGS" param="VehicleNaviAtcSeparateSettings" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 使用 vNAVI 专用 ATC 设置

**菜单:** ATC · 自动转向 \> 原车导航 ATC \> ATC 设置来源

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcSeparateSettings -->
<a id="VehicleNaviAtcSeparateSettings"></a>

## 使用 vNAVI 专用 ATC 设置

`VehicleNaviAtcSeparateSettings`

开启后使用 TBT·ATC 中的 vNAVI 专用设置。关闭时沿用 Carrot 导航的 ATC 设置。原车导航联动由原车导航 ATC 开关控制。

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcSeparateSettings -->
<!-- CARROT:AUTO:SOURCE facts="33ddd61b8ad200a305a62194a08f0c6cfccee969285fca65b3e5c613499b133c" semantic="c01f523b5c5a9a93dec28b6031752d3b25edd0cdce0ea8ee56ff812fe5924779" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** ATC · 自动转向 \> 原车导航 ATC \> ATC 设置来源
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcSeparateSettings -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcSeparateSettings -->
<!-- CARROT:REVIEW reviewed-for="c01f523b5c5a9a93dec28b6031752d3b25edd0cdce0ea8ee56ff812fe5924779" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

开启后使用 TBT·ATC 中的 vNAVI 专用设置。关闭时沿用 Carrot 导航的 ATC 设置。原车导航联动由原车导航 ATC 开关控制。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

请同时检查相关上级设置及导航状态。开启后先核对方向、距离和目标速度；行为不符预期时关闭。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

实车CAN接收与实际驾驶验证仍需分别检查。 [参考](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcSeparateSettings -->

<!-- CARROT:SETTING:END VehicleNaviAtcSeparateSettings -->
