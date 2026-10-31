<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_LANECHANGE" param="ManualLaneChangeIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 手动变道转向灯（试验）

**菜单:** 驾驶控制 \> 转向 \> 变道 (自动转向)

---

<!-- CARROT:SETTING:BEGIN ManualLaneChangeIndicator -->
<a id="ManualLaneChangeIndicator"></a>

## 手动变道转向灯（试验）

`ManualLaneChangeIndicator`

驾驶员转向并接近车道边界时请求一次转向灯；该信号不会触发自动变道。需要至少30km/h、同方向转向输入及连续接近车道边界。独立于ATC设置和准备提示；边界置信度降低后最多跟踪1秒。不与正在执行的自动变道或其他转向灯请求重叠。默认关闭，仅支持Ioniq 5 PE、Jetson USB2CAN及AutoBlinkerControl 1或2。实车验证尚未完成。 再次请求须间隔至少3秒、转向灯连续熄灭1秒，并重新满足转向及接近车道线条件。防止反馈触发自动转向的保护仍保持至少12秒。

<!-- CARROT:AUTO:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:AUTO:SOURCE facts="01be183749d56adf7e065b763b305fd691e9a70d81f0bcd57d942ed1a16c7cde" semantic="d55612c9bb6b541e4a40b8c68b7f7a69b822d85c55649674f9013d00b553118a" review="current" -->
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
