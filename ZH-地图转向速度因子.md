<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CURVE" param="MapTurnSpeedFactor" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 地图转向速度因子

**菜单:** 驾驶控制 \> 速度与减速 \> 弯道与转弯

---

<!-- CARROT:SETTING:BEGIN MapTurnSpeedFactor -->
<a id="MapTurnSpeedFactor"></a>

## 地图转向速度因子

`MapTurnSpeedFactor`

值越小，导航路线转弯目标车速越低。 松开油门后恢复减速。

<!-- CARROT:AUTO:BEGIN MapTurnSpeedFactor -->
<!-- CARROT:AUTO:SOURCE facts="e400cfa317b5c98972fbc33d4b15e433b4771e4f0d1d2f3e4a4bce6dd6496d95" semantic="15ff10423f53d125148acd64b1ffcdbe6578820d7f59d4205c3fe2df099564a5" review="needs_review" -->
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
