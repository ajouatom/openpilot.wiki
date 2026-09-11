<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 前车加速响应 (0)

**菜单:** 驾驶控制 \> 巡航与车距 \> 车距

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## 前车加速响应 (0)

`LeadAccelResponse`

设置所有车距级别的前车起步及加速跟随强度。1～3级减弱小幅变化和目标车距附近的响应，4级快速响应，5级保持原有的即时最大响应。1～4级增强在0.80/0.60/0.40/0.15秒内逐渐增加，输入减弱时立即减小。最大增强时aChangeCost为190/170/130/36/10，jerk代价为原值的95/85/70/35/15%。3～5级在稳定雷达前车存在时也适用于cruise来源；4～5级在前车加速时优先采用所选TFollowGap。达到目标车距、前车停止加速或接近过快时立即取消增强。MPC之后不额外增加加速度，并保留CruiseMaxVals、弯道、切入和危险距离限制。变道开始和结束时禁用增强及4～5级TF例外。 0–4级在识别新的雷达前车时，将超出基础跟车距离的余量的一半作为附加TF候选值。随后只补充由实际车距新增长支持的候选增量，不会反复补充同一余量。基础TF与附加TF之和以2.5秒为上限，但不会缩短更大的基础TF。两级滤波使回收速度平缓变化，0级最慢。MPC使用相同的接收和回收规则预测未来余量。前车静止时保持，低速时回收更慢。5级不增加附加TF。此功能替代原有的相对接近速度距离余量，不叠加使用。 安全模式的4–5级保留原有起步响应和加速增强启动方式。仅当本车加速强于前车、即将追上目标车距时，逐步降低未来的正加速度上限。前车再次加速或车距充分拉开时取消额外限制。该安全模式加速限制本身不增加车距余量，保留安全模式原有的加速上限、TF处理和制动限制。 减速预览独立于响应级别运行。控制启用期间，相对加速度减小、前车在雷达与视觉之间切换或消失时，剩余补偿会逐步解除。驾驶员踩下加速或制动踏板，或纵向控制退出时，补偿立即清零。

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="e582b5d8085255b57af497a2988877d8b63804162c5ba9a51089aa13e5ec2ec2" semantic="75849d33c5333e24a642f0c93e4e8bd1939705898a0fd01d344079a2c9782755" review="needs_review" -->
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
<!-- CARROT:REVIEW reviewed-for="75849d33c5333e24a642f0c93e4e8bd1939705898a0fd01d344079a2c9782755" reviewed-at="2026-09-11T22:54:05.204387+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

较低级别缓慢回收车距余量，较高级别更积极地响应前车加速。0级不增强加速，余量回收最慢；5级保持最大跟随，不增加附加TF。

0–4级在新识别雷达前车时接收基础目标之外余量的一半，随后只补充由实际车距新增长支持的候选增量。同一余量不会反复补充，两级滤波使回收速度平缓变化。

MPC使用相同的接收和回收规则预测未来余量。新前车余量的应用曲线在开始和结束时也平滑衔接。

起步后前车加速度短暂下降，只要车距继续增大仍可接受余量。前车静止时保持附加TF，低速时缓慢回收。

1–4级逐渐增强加速。4–5级在前车加速且间距增大时优先采用所选车距，并保留安全模式原有的正加速度限制。

减速预览独立于响应级别运行。控制启用期间，相对加速度减小、前车在雷达与视觉之间切换或消失时，剩余补偿会逐步解除。驾驶员踩下加速或制动踏板，或纵向控制退出时，补偿立即清零。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

保持驾驶模式和基础车距不变，每次比较一个级别。同时观察起步延迟、接近时的减速和同速后的车距回收。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

附加TF仅调整MPC的舒适距离偏好，替代原有接近余量，并保留实际前车位置、制动约束和加速限制。
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END LeadAccelResponse -->

<!-- CARROT:SETTING:END LeadAccelResponse -->
