<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_LONGTUNE" param="LongTuningKiV" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 纵向 KiV(0)x0.01

**菜单:** 驾驶控制 \> 巡航与车距 \> 加减速调校

---

<!-- CARROT:SETTING:BEGIN LongTuningKiV -->
<a id="LongTuningKiV"></a>

## 纵向 KiV(0)x0.01

`LongTuningKiV`

纵向控制积分增益。现代、起亚和捷尼赛思车型为确保安全固定为 Ki 0，因此不会显示或应用此设置。 丰田/雷克萨斯的通用 Ki=0 固定，以避免与专用控制器重复补偿；此设置隐藏且不应用保存值。

<!-- CARROT:AUTO:BEGIN LongTuningKiV -->
<!-- CARROT:AUTO:SOURCE facts="4a8dc4703e5031b16b42529513866eaa889ed75a3e17b5b37f7eaed9d271abed" semantic="890d6e836ba4954e05a0e15222637fbca349f1575a424f12c1745f3c51d56f68" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `0`
- **范围:** `0` ~ `2000`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 巡航与车距 \> 加减速调校
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LongTuningKiV -->

<!-- CARROT:MANUAL:BEGIN LongTuningKiV -->
<!-- CARROT:REVIEW reviewed-for="890d6e836ba4954e05a0e15222637fbca349f1575a424f12c1745f3c51d56f68" reviewed-at="2026-10-09T18:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### ??

现代/起亚/捷尼赛思将通用 Kp/Ki/Kf 固定为 1/0/1。丰田/雷克萨斯由专用车辆控制器补偿加速度，因此通用增益固定为 0/0/1。这两类品牌均隐藏这三个设置且不应用保存值；停车控制和加速度限制保持有效。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END LongTuningKiV -->

<!-- CARROT:SETTING:END LongTuningKiV -->
