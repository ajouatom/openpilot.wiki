<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_TBT" param="VehicleNaviAtcTurnSpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC 转弯速度

**菜单:** ATC · 自动转向 \> 原车导航 ATC \> TBT · ATC 联动

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcTurnSpeed -->
<a id="VehicleNaviAtcTurnSpeed"></a>

## ATC 转弯速度

`VehicleNaviAtcTurnSpeed`

(APN) 0: 不使用, 转向速度

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcTurnSpeed -->
<!-- CARROT:AUTO:SOURCE facts="9b58cc9f7200ad4bf2e2b2ccce7a6c012fd5b4d0936ec9a1c3fea536143ae513" semantic="57eb983725480aec4a10f3c177f8a0945723bb9905cbdbbdfd08c671e37a68d9" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `20km/h`
- **范围:** `0km/h` ~ `100km/h`
- **步长:** `5`
- **显示单位:** `km/h`
- **菜单:** ATC · 自动转向 \> 原车导航 ATC \> TBT · ATC 联动
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcTurnSpeed -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcTurnSpeed -->
<!-- CARROT:REVIEW reviewed-for="57eb983725480aec4a10f3c177f8a0945723bb9905cbdbbdfd08c671e37a68d9" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

设置转弯目标速度。提高数值会请求更快转弯，降低则更慢；0表示不使用此速度设置。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

启用vNAVI路线驾驶和原车专用设置后生效，否则采用共享Carrot ATC设置。更改后请核对导航提示及实际行为。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

实车CAN接收与实际驾驶验证仍需分别检查。 [参考](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcTurnSpeed -->

<!-- CARROT:SETTING:END VehicleNaviAtcTurnSpeed -->
