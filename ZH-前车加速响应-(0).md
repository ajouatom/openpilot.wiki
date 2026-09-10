<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 前车加速响应 (0)

**菜单:** 驾驶控制 \> 巡航与车距 \> 车距

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## 前车加速响应 (0)

`LeadAccelResponse`

设置所有车距级别的前车起步及加速跟随强度。1～3级减弱小幅变化和目标车距附近的响应，4级快速响应，5级保持原有的即时最大响应。1～4级增强在0.80/0.60/0.40/0.15秒内逐渐增加，输入减弱时立即减小。最大增强时aChangeCost为190/170/130/36/10，jerk代价为原值的95/85/70/35/15%。3～5级在稳定雷达前车存在时也适用于cruise来源；4～5级在前车加速时优先采用所选TFollowGap。达到目标车距、前车停止加速或接近过快时立即取消增强。MPC之后不额外增加加速度，并保留CruiseMaxVals、弯道、切入和危险距离限制。变道开始和结束时禁用增强及4～5级TF例外。 0–4级在识别新的雷达前车或停车后起步时，将超出基础跟车距离的余量的一半转换为附加TF。基础TF与附加TF之和以2.5秒为上限，但不会缩短更大的基础TF。附加TF通过一阶滤波逐渐回收，0级最慢；前车静止时保持，低速时回收更慢。5级不增加附加TF。此功能替代原有的相对接近速度距离余量，不叠加使用。 安全模式的4–5级保留原有起步响应和加速增强启动方式。仅当本车加速强于前车、即将追上目标车距时，逐步降低未来的正加速度上限。前车再次加速或车距充分拉开时取消额外限制。该安全模式加速限制本身不增加车距余量，保留安全模式原有的加速上限、TF处理和制动限制。

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="32de7e867dab8d040fe125720fe2ab8bb59e14ac0c7f527aadebd2ac8f77e115" semantic="c4bf2f626b19fb5a98cb617edf4fdd07bfe9f9ef2f9332945277ddcab888c666" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 0 从容跟随 (`0`)
- **范围:** 0 从容跟随 (`0`) ~ 5 最大跟随（测试） (`5`)
- **步长:** `1`
- **选项:** `0` 0 从容跟随, `1` 1 最柔和, `2` 2 平缓跟随, `3` 3 均衡跟随, `4` 4 快速跟随, `5` 5 最大跟随（测试）
- **菜单:** 驾驶控制 \> 巡航与车距 \> 车距
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadAccelResponse -->

<!-- CARROT:MANUAL:BEGIN LeadAccelResponse -->
<!-- CARROT:REVIEW reviewed-for="800b4964644a18c0032ca308130abdc798af7db0e1674cff682d4e708e7d45e1" reviewed-at="2026-09-09T10:04:07.315771+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 工作方式

调整对前车起步和加速的跟随响应。低级别减弱小幅加速变化及目标车距附近的反应，并逐渐启用增强；高级别跟随更快，最高级别保持原有的即时最大响应。

前车减速、间距不足、接近过快或目标丢失时立即取消增强。变道开始和结束时也禁用增强。最高两个级别保留所选TF优先条件，同时保留原有的车距和加速度限制。
接近较慢前车时，级别越低，MPC距离偏好的临时余量越大。1–4级在同速后取消此余量，0和5级不增加接近修正。

识别新前车时逐步应用余量；接近静止车辆等已需要较强制动的情况下，额外余量会减小。原有TF、实际前车位置和危险距离约束保持有效，不会将制动限制为固定的轻微减速。
安全模式的4–5级保留原有起步响应和加速增强启动方式。仅当本车加速强于前车、即将追上目标车距时，逐步降低未来的正加速度上限。前车再次加速或车距充分拉开时取消额外限制。不增加新的车距余量，保留安全模式原有的加速上限、TF处理和制动限制。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

评估舒适跟车时从较低级别开始，每次调整一级。最高级别不会增加加速增强启动延迟。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:MANUAL:END LeadAccelResponse -->

<!-- CARROT:SETTING:END LeadAccelResponse -->
