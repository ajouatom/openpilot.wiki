<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_TBT" param="VehicleNaviRouteDrive" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# vNAVI 路线驾驶

**菜单:** ATC · 自动转向 \> 原车导航 ATC \> TBT · ATC 联动

---

<!-- CARROT:SETTING:BEGIN VehicleNaviRouteDrive -->
<a id="VehicleNaviRouteDrive"></a>

## vNAVI 路线驾驶

`VehicleNaviRouteDrive`

将兼容的原车导航提示用于ATC及基于地图道路构建的局部路线。默认关闭，外部导航优先。现代/起亚CAN-FD优先使用有效24字节TBT；没有TBT的车辆也可使用ADASIS已选导航路线中的明确左转或右转。不使用无目的地的预测路线，重新规划、取消导航或接收超时会清除候选。按协议而非车型判断兼容性，不恢复原车完整路线。

<!-- CARROT:AUTO:BEGIN VehicleNaviRouteDrive -->
<!-- CARROT:AUTO:SOURCE facts="c98958e9faf5d22196a0799c9c09d34ed8567727dde03cf573f369b34fb3fb04" semantic="844f395cf7d1e1c335bb192a3648a1fdffe0241a9a5980cda588e11eeb4798c9" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** ATC · 自动转向 \> 原车导航 ATC \> TBT · ATC 联动
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviRouteDrive -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviRouteDrive -->
<!-- CARROT:REVIEW reviewed-for="844f395cf7d1e1c335bb192a3648a1fdffe0241a9a5980cda588e11eeb4798c9" reviewed-at="2026-12-09T12:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

开启后将原车导航提示接入现有ATC，关闭则不使用此输入。外部导航连接和外部目的地导航优先。

有效24字节TBT优先。没有TBT的车辆可使用相同ADASIS协议中已选导航路线的明确左转或右转。不使用无目的地的预测路线，重新规划、取消导航或接收超时会清除候选。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

请同时检查相关上级设置及导航状态。开启后先核对方向、距离和目标速度；行为不符预期时关闭。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

ADASIS补充输入仅适用于普通道路45~135度转弯，不推断小角度分岔、掉头、复合路口或环岛。新候选等待1秒，经过转向点后最多保持35米或8秒。接收过明确TBT后，即使通信中断也不会切换到此补充输入。

不恢复原车完整路线，仍遵循现有ATC转向和变道条件。CAN接收验证与实际道路验证是不同的检查。[说明](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/lane-change.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviRouteDrive -->

<!-- CARROT:SETTING:END VehicleNaviRouteDrive -->
