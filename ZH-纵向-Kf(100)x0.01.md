<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_LONGTUNE" param="LongTuningKf" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 纵向 Kf(100)x0.01

**菜单:** 驾驶控制 \> 巡航与车距 \> 加减速调校

---

<!-- CARROT:SETTING:BEGIN LongTuningKf -->
<a id="LongTuningKf"></a>

## 纵向 Kf(100)x0.01

`LongTuningKf`

在加速和制动方向预先应用目标加速度。现代、起亚和捷尼赛思车型为确保安全固定为 Kf 1.0，因此不会显示或应用此设置。 丰田/雷克萨斯的通用 Kf=1 固定，以避免与专用控制器重复补偿；此设置隐藏且不应用保存值。

<!-- CARROT:AUTO:BEGIN LongTuningKf -->
<!-- CARROT:AUTO:SOURCE facts="c79fd6408546bcd215771d68e76ab0391e823a9251262b4c816d0b28b0ff6f52" semantic="0f0ca0199f0bc84e2f0e30c77214b0de27af0fa77ceca316981c6b449b9a8234" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `100`
- **范围:** `0` ~ `200`
- **步长:** `5`
- **菜单:** 驾驶控制 \> 巡航与车距 \> 加减速调校
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LongTuningKf -->

<!-- CARROT:MANUAL:BEGIN LongTuningKf -->
<!-- CARROT:REVIEW reviewed-for="0f0ca0199f0bc84e2f0e30c77214b0de27af0fa77ceca316981c6b449b9a8234" reviewed-at="2026-10-09T18:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### ??

现代/起亚/捷尼赛思将通用 Kp/Ki/Kf 固定为 1/0/1。丰田/雷克萨斯由专用车辆控制器补偿加速度，因此通用增益固定为 0/0/1。这两类品牌均隐藏这三个设置且不应用保存值；停车控制和加速度限制保持有效。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END LongTuningKf -->

<!-- CARROT:SETTING:END LongTuningKf -->
