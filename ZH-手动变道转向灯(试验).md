<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_LANECHANGE" param="ManualLaneChangeIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 手动变道转向灯（试验）

**菜单:** 驾驶控制 \> 转向 \> 变道 (自动转向)

---

<!-- CARROT:SETTING:BEGIN ManualLaneChangeIndicator -->
<a id="ManualLaneChangeIndicator"></a>

## 手动变道转向灯（试验）

`ManualLaneChangeIndicator`

车速至少30km/h，确认同方向转向0.15秒后，松手或短暂反向施力但仍接近边界时最多保留意图1.5秒；停止接近超过0.3秒、回退超过0.15米或单次跟踪超过4秒则取消。须有新鲜的原车白色车道线识别、相邻车道外侧线和道路边缘余量；黄色中央线、道路边缘及未知相邻车道均阻止触发。 独立于ATC及250米选项，不请求自动转向。默认关闭，仅支持Ioniq 5 PE、Jetson USB2CAN及自动转向灯模式1或2。再次请求须间隔3秒且连续熄灯1秒，自动转向反馈隔离至少12秒。不能保证真实车道或安全间距，修改后仍需实车验证。

<!-- CARROT:AUTO:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:AUTO:SOURCE facts="e41f45ea7007dc68bd15759297274fa83f73321fedabacb0e0ec7a13f9240e78" semantic="f73e8366014e8c72672a396ff9a8b8b7145f4c4662d688181a8b9efb892590b6" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 转向 \> 变道 (自动转向)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ManualLaneChangeIndicator -->

<!-- CARROT:MANUAL:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:REVIEW reviewed-for="d55612c9bb6b541e4a40b8c68b7f7a69b822d85c55649674f9013d00b553118a" reviewed-at="2026-10-31T02:32:43+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

开启后，在驾驶员持续同向转向且两侧车道边界可靠移动时，请求一次现有转向灯输出。仅适用于 Ioniq 5 PE 的 Jetson USB2CAN 与 AutoBlinkerControl 1 或 2，不使用 SPAS；ATC 准备期间仍可检测，但正在执行的自动变道或其他转向灯请求优先。关闭后不产生新请求。

本选项独立于 ATC 和 250 米选项，两者关闭时仍可使用。
要跨越的边界必须在最近1秒内被可靠识别，两侧边界仍须连续一致移动。输入中断、边界突变或反向转向会丢弃候选。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

驾驶员自行完成转向。此转向灯不会请求自动变道转向；同侧灯反馈和合成拨杆输入至少隔离 12 秒，并等待确认熄灭。
再次请求须距上次至少3秒，转向灯状态有效且连续熄灭1秒，并重新满足驾驶员转向及接近车道线条件。不会每3秒自动重复。快速请求相反方向时，仍保留原方向的自动转向反馈隔离保护。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

关闭后，已经请求的原车一次触发闪烁可能继续。实车灯光和真实变道识别尚未验证；本功能不判断后方交通或安全间距。

支持车辆开启此选项时，独立观察器每秒最多记录一次近期转向、车道边界接近、假设亮灯、回退与识别失败原因。观察器不请求亮灯或自动转向，原有灯光逻辑保持不变。0.9米半宽仅为验证假设，不代表实际轮胎接触或已确认的变道意图。
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END ManualLaneChangeIndicator -->

<!-- CARROT:SETTING:END ManualLaneChangeIndicator -->
