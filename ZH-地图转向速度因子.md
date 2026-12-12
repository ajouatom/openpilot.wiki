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
<!-- CARROT:AUTO:SOURCE facts="a92b4c0d502715ae8608dcba7e3be4e71bb441017f282036a111f289b70e14ae" semantic="67831044e3e49c1817569e516ed4f7aa5e09ba9ac01556d15d48ed63511a12d1" review="needs_review" -->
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
<!-- CARROT:REVIEW reviewed-for="adae009838c1517539eba619be16631d70958a9c2e3685965c70b677c48994be" reviewed-at="2026-12-12T12:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

路线转弯减速根据剩余距离及当前车速与目标速度的差值计算。速度差较大时预留最多两秒的控制响应时间，达到目标速度后取消额外余量。不再直接采用固定五秒前瞻位置的低速，没有单独的时间设置。此计算仅用于路线转弯，不影响摄像头、减速带或原车CAN弯道。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END MapTurnSpeedFactor -->

<!-- CARROT:SETTING:END MapTurnSpeedFactor -->
