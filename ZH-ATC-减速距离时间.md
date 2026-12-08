<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_TBT" param="VehicleNaviAtcTurnEnd" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC 减速距离时间

**菜单:** 驾驶控制 \> 原车导航 (vNAVI) \> TBT · ATC 联动

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcTurnEnd -->
<a id="VehicleNaviAtcTurnEnd"></a>

## ATC 减速距离时间

`VehicleNaviAtcTurnEnd`

(APN) NOO 完成时间距离 (速度 × 时间)

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcTurnEnd -->
<!-- CARROT:AUTO:SOURCE facts="0cb47d7d9f9bd9a83a1dd18e2f570dd9f7a978333cdf5e79d065a00c161ecfa3" semantic="f89d0e30a1a4cc50918448fc738c5aeb4fd663adc5060e25a1416b829629c3bb" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `6`
- **范围:** `0` ~ `30`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 原车导航 (vNAVI) \> TBT · ATC 联动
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
