<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CURVE" param="MapTurnSpeedFactor" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 地图转向速度因子

**菜单:** 驾驶控制 \> 速度与减速 \> 弯道与转弯

---

<!-- CARROT:SETTING:BEGIN MapTurnSpeedFactor -->
<a id="MapTurnSpeedFactor"></a>

## 地图转向速度因子

`MapTurnSpeedFactor`

数值越低，导航路线转弯目标速度越低。按当前车速提前约五秒采用较低限速，同时保留当前弯道限制。预览范围受有效路线长度限制。此提前量不适用于摄像头、减速带或原车CAN弯道。

<!-- CARROT:AUTO:BEGIN MapTurnSpeedFactor -->
<!-- CARROT:AUTO:SOURCE facts="444142e280b2ac9a8558db4c5c59e7838fe68b4e12b975cf28027282ecd9b0b3" semantic="bcdae8ae96b0409c6b91c4a5d1e782bfea33985a8bffab005068e3d0cf7cbf1d" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `100%`
- **范围:** `50%` ~ `300%`
- **步长:** `10`
- **显示单位:** `%`
- **菜单:** 驾驶控制 \> 速度与减速 \> 弯道与转弯
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END MapTurnSpeedFactor -->

<!-- CARROT:MANUAL:BEGIN MapTurnSpeedFactor -->
<!-- CARROT:REVIEW reviewed-for="bcdae8ae96b0409c6b91c4a5d1e782bfea33985a8bffab005068e3d0cf7cbf1d" reviewed-at="2026-12-11T16:10:56+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

生成路线速度表后，提前采用当前车速约五秒距离内的较低限速，并保留当前弯道限制。长弯不会消耗额外提前量，也不会因出口之后速度较高而提前解除限制。摄像头、减速带及原车CAN弯道独立计算。有效路线长度限制预览范围，没有单独时间设置。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END MapTurnSpeedFactor -->

<!-- CARROT:SETTING:END MapTurnSpeedFactor -->
