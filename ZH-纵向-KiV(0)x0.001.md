<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_LONGTUNE" param="LongTuningKiV" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 纵向 KiV(0)x0.001

**菜单:** 驾驶控制 \> 巡航与车距 \> 加减速调校

---

<!-- CARROT:SETTING:BEGIN LongTuningKiV -->
<a id="LongTuningKiV"></a>

## 纵向 KiV(0)x0.001

`LongTuningKiV`

修正累积车速误差。 现代、起亚、捷尼赛思及丰田、雷克萨斯固定为 0。 配备 Comma Pedal 的 Ray EV 使用设定值。

<!-- CARROT:AUTO:BEGIN LongTuningKiV -->
<!-- CARROT:AUTO:SOURCE facts="fa91112577a40d24004c9188f2be739f63e0b633854f7371eb5364e85fba7626" semantic="c7a9acac8baac9bf7974c1546306414eff8a86d2a6c8cb0e48ed9e54b6b92126" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `0`
- **范围:** `0` ~ `2000`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 巡航与车距 \> 加减速调校
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LongTuningKiV -->

<!-- CARROT:MANUAL:BEGIN LongTuningKiV -->
<!-- CARROT:REVIEW reviewed-for="408a16f2cac3b273bfca7a6a8fe50a70b9f2aed1b3ad6042d70f49451eb04700" reviewed-at="2026-11-11T05:33:10.295260+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 动作

Ray EV 检测到 Comma Pedal 且启用 openpilot 纵向控制后，会显示 Long Kp/Ki/Kf，并将保存值用于速度 PID。启动时读取保存值，运行期间约每秒更新一次。

其他现代/起亚/捷尼赛思配置的通用 Kp/Ki/Kf 固定为 1/0/1。丰田/雷克萨斯由专用车辆控制器补偿加速度，通用增益固定为 0/0/1。
实际 Ki 系数为保存值 × 0.001。保存值 50 对应 0.050，100 对应 0.100。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END LongTuningKiV -->

<!-- CARROT:SETTING:END LongTuningKiV -->
