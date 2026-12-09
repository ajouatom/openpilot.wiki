<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_TBT" param="VehicleNaviAtcRightLaneChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 右转前自动变道距离

**菜单:** ATC · 自动转向 \> 原车导航 ATC \> TBT · ATC 联动

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcRightLaneChange -->
<a id="VehicleNaviAtcRightLaneChange"></a>

## 右转前自动变道距离

`VehicleNaviAtcRightLaneChange`

0米关闭。确认是高速公路时使用设定距离，其他情况最多500米。适用现有 ATC 变道条件。

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcRightLaneChange -->
<!-- CARROT:AUTO:SOURCE facts="70e11e8af4b105fca7e283cb48287edc265b1f9acf4e80865ee46646f3ce60a4" semantic="435e5e28e5fb045828d6c77be2cd1115e5a5ca99734fce80b19f33000354fc04" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `0m`
- **范围:** `0m` ~ `2000m`
- **步长:** `50`
- **显示单位:** `m`
- **菜单:** ATC · 自动转向 \> 原车导航 ATC \> TBT · ATC 联动
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcRightLaneChange -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcRightLaneChange -->
<!-- CARROT:REVIEW reviewed-for="435e5e28e5fb045828d6c77be2cd1115e5a5ca99734fce80b19f33000354fc04" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

0米关闭。确认是高速公路时使用设定距离，其他情况最多500米。适用现有 ATC 变道条件。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

启用vNAVI路线驾驶和原车专用设置后生效，否则采用共享Carrot ATC设置。更改后请核对导航提示及实际行为。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

实车CAN接收与实际驾驶验证仍需分别检查。 [参考](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcRightLaneChange -->

<!-- CARROT:SETTING:END VehicleNaviAtcRightLaneChange -->
