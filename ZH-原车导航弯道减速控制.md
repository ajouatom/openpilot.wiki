<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CURVE" param="VehicleNaviCurveControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 原车导航弯道减速控制

**菜单:** 驾驶控制 \> 速度与减速 \> 弯道与转弯

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveControl -->
<a id="VehicleNaviCurveControl"></a>

## 原车导航弯道减速控制

`VehicleNaviCurveControl`

外部导航未连接时，使用支持的现代、起亚、捷尼赛思原车导航弯道信息，在高速公路和匝道弯道前减速。需要有效路径和最新道路信息，默认关闭。

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveControl -->
<!-- CARROT:AUTO:SOURCE facts="a88343798b77cf9b30e9edfdeab59849525ea7cbd0ceaddde21a16bc4ea043e8" semantic="c120f6ec7550e093165934396e842d1e260e220a7df544ae5de477660ed6c1cd" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 速度与减速 \> 弯道与转弯
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCurveControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCurveControl -->
<!-- CARROT:REVIEW reviewed-for="c120f6ec7550e093165934396e842d1e260e220a7df544ae5de477660ed6c1cd" reviewed-at="2026-11-27T03:38:19Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

开启时将有效的原车导航弯道作为减速依据。关闭则解除弯道控制，但可能保留参考速度显示。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

仅适用于支持的原车导航数据。外部导航连接、路径过期或道路信息丢失时不应用。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

计算速度并不保证道路安全；其他更低的目标速度仍然优先。
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END VehicleNaviCurveControl -->

<!-- CARROT:SETTING:END VehicleNaviCurveControl -->
