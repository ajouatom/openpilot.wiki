<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_TBT" param="VehicleNaviAtcTurnEnd" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC 减速距离时间

**菜单:** ATC · 自动转向 \> 原车导航 ATC \> TBT · ATC 联动

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcTurnEnd -->
<a id="VehicleNaviAtcTurnEnd"></a>

## ATC 减速距离时间

`VehicleNaviAtcTurnEnd`

减速完成距离为车速 × 设定时间。

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcTurnEnd -->
<!-- CARROT:AUTO:SOURCE facts="26fdd6d1fe1ac38ea79a067e3f20550fe98f60f23adb01b0cb03ba29a22b0efa" semantic="f57bda380fefe508ecae64ee71977dda9a2f04abd436fcf2f4f29f08af53c406" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `6`
- **范围:** `0` ~ `30`
- **步长:** `1`
- **菜单:** ATC · 自动转向 \> 原车导航 ATC \> TBT · ATC 联动
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcTurnEnd -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcTurnEnd -->
<!-- CARROT:REVIEW reviewed-for="f89d0e30a1a4cc50918448fc738c5aeb4fd663adc5060e25a1416b829629c3bb" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

以车速乘时间确定ATC减速完成的提前距离。提高数值会请求更早达到目标速度，降低则更接近转弯时完成。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

启用vNAVI路线驾驶和原车专用设置后生效，否则采用共享Carrot ATC设置。更改后请核对导航提示及实际行为。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

实车CAN接收与实际驾驶验证仍需分别检查。 [参考](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcTurnEnd -->

<!-- CARROT:SETTING:END VehicleNaviAtcTurnEnd -->
