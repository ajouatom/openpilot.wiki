<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_TBT" param="VehicleNaviAtcHighwaySpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# vNAVI ATC 高速公路及快速路速度

**菜单:** 驾驶控制 \> 原车导航 (vNAVI) \> TBT · ATC 联动

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcHighwaySpeed -->
<a id="VehicleNaviAtcHighwaySpeed"></a>

## vNAVI ATC 高速公路及快速路速度

`VehicleNaviAtcHighwaySpeed`

在确认的高速公路和快速路上设置 ATC 转弯与分岔目标速度。设为 0 时沿用原有速度逻辑。

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcHighwaySpeed -->
<!-- CARROT:AUTO:SOURCE facts="36b9a6879399245d907e7714eb9fd8f2a33fb10aa32efe4a7b8d85c393c4c3ab" semantic="ecf917dc8b785c71270d8fd2076707ec3705c1e74c2c8cda7a4e9e6b5fb20cc0" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `0km/h`
- **范围:** `0km/h` ~ `120km/h`
- **步长:** `5`
- **显示单位:** `km/h`
- **菜单:** 驾驶控制 \> 原车导航 (vNAVI) \> TBT · ATC 联动
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcHighwaySpeed -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcHighwaySpeed -->
<!-- CARROT:REVIEW reviewed-for="ecf917dc8b785c71270d8fd2076707ec3705c1e74c2c8cda7a4e9e6b5fb20cc0" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

在确认的高速公路和快速路上设置 ATC 转弯与分岔目标速度。设为 0 时沿用原有速度逻辑。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

启用vNAVI路线驾驶和原车专用设置后生效，否则采用共享Carrot ATC设置。更改后请核对导航提示及实际行为。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

实车CAN接收与实际驾驶验证仍需分别检查。 [参考](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcHighwaySpeed -->

<!-- CARROT:SETTING:END VehicleNaviAtcHighwaySpeed -->
