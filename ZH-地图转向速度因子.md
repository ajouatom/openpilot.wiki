<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CURVE" param="MapTurnSpeedFactor" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 地图转向速度因子

**菜单:** 驾驶控制 \> 速度与减速 \> 弯道与转弯

---

<!-- CARROT:SETTING:BEGIN MapTurnSpeedFactor -->
<a id="MapTurnSpeedFactor"></a>

## 地图转向速度因子

`MapTurnSpeedFactor`

数值越低，导航路线转弯目标速度越低。减速余量根据剩余距离和当前与目标速度之差计算，车速已足够低时减少余量。结合周围路线判断小幅孤立折点，并用较短范围检查紧凑急弯。驶出弯道进入直线后解除已通过弯道的限制；松开油门后恢复路线减速。摄像头、减速带和原车CAN弯道独立计算。 需要大幅减速时最多额外提前两秒，接近弯道时逐步减少提前量。

<!-- CARROT:AUTO:BEGIN MapTurnSpeedFactor -->
<!-- CARROT:AUTO:SOURCE facts="1ac4228961976f820c44abddf8323b66686dd5bf5febe09ff4fa35ae78e44f5f" semantic="d107261928a008ccfa3e4a8ef7efb675fe196295907e52b801514adcc389fdea" review="current" -->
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
<!-- CARROT:REVIEW reviewed-for="d107261928a008ccfa3e4a8ef7efb675fe196295907e52b801514adcc389fdea" reviewed-at="2026-12-13T10:48:43+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

路线转弯减速根据剩余距离及当前车速与目标速度的差值计算。速度差较大时，在原有两秒基础上最多增加两秒提前量。接近弯道时逐步减少额外余量，避免延长低速保持区间。达到目标速度后余量归零。不再直接采用固定五秒前瞻位置的低速，没有单独的时间设置。此计算仅用于路线转弯，不影响摄像头、减速带或原车CAN弯道。
紧凑急弯还使用较短范围检查。路线转弯时踩下油门可覆盖限速，松开后恢复当前位置的路线减速。

<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END MapTurnSpeedFactor -->

<!-- CARROT:SETTING:END MapTurnSpeedFactor -->
