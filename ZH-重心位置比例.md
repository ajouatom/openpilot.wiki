<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_FEEL" param="CenterToFrontRatio" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 重心位置比例

**菜单:** 驾驶控制 \> 转向 \> 转向手感

---

<!-- CARROT:SETTING:BEGIN CenterToFrontRatio -->
<a id="CenterToFrontRatio"></a>

## 重心位置比例

`CenterToFrontRatio`

40%=轴距×0.40，每步=0.01，重启后生效。 入弯偏晚可小幅增加，入弯切向内侧可小幅减小；效果因车道模式和车辆而异。 SAD补偿延迟，本项调整运动预测。比较时保持SAD和SR不变。 不能仅凭直线摆动决定方向。变差时恢复原值，关闭自定义可恢复车型默认值。

<!-- CARROT:AUTO:BEGIN CenterToFrontRatio -->
<!-- CARROT:AUTO:SOURCE facts="35c3671fe86e828e65e288e028975f63d3e6dca29245d7581149f3b7c955d08f" semantic="7824f84e064584ab26854f86c690f3abf38f091e63f17d3ece942333a1daeb88" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `40%`
- **范围:** `31%` ~ `69%`
- **步长:** `1`
- **显示单位:** `%`
- **菜单:** 驾驶控制 \> 转向 \> 转向手感
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CenterToFrontRatio -->

<!-- CARROT:MANUAL:BEGIN CenterToFrontRatio -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CenterToFrontRatio -->

<!-- CARROT:SETTING:END CenterToFrontRatio -->
