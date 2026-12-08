<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_TBT" param="VehicleNaviRouteDrive" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# vNAVI 路线驾驶

**菜单:** 驾驶控制 \> 原车导航 (vNAVI) \> TBT · ATC 联动

---

<!-- CARROT:SETTING:BEGIN VehicleNaviRouteDrive -->
<a id="VehicleNaviRouteDrive"></a>

## vNAVI 路线驾驶

`VehicleNaviRouteDrive`

将兼容的原车转向提示用于ATC及基于地图道路构建的局部路线。默认关闭，外部导航优先。现代/起亚CAN-FD可接收有效24字节提示，不按车型名单限制；数据缺失或不兼容时不启用。这不是原车完整路线。

<!-- CARROT:AUTO:BEGIN VehicleNaviRouteDrive -->
<!-- CARROT:AUTO:SOURCE facts="bc7853620aeef2ac390e04331980b4d245468819480fba7fce8150b4ef3f833b" semantic="89e87d7476b94325502d2c4a58874de5de23cff6022c44197c5b36fec812e9e1" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 原车导航 (vNAVI) \> TBT · ATC 联动
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviRouteDrive -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviRouteDrive -->
<!-- CARROT:REVIEW reviewed-for="89e87d7476b94325502d2c4a58874de5de23cff6022c44197c5b36fec812e9e1" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

将兼容的原车转向提示用于ATC及基于地图道路构建的局部路线。默认关闭，外部导航优先。现代/起亚CAN-FD可接收有效24字节提示，不按车型名单限制；数据缺失或不兼容时不启用。这不是原车完整路线。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

请同时检查相关上级设置及导航状态。开启后先核对方向、距离和目标速度；行为不符预期时关闭。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

实车CAN接收与实际驾驶验证仍需分别检查。 [参考](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/lane-change.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviRouteDrive -->

<!-- CARROT:SETTING:END VehicleNaviRouteDrive -->
