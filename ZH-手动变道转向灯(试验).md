<!-- CARROT:GENERATED schema="1" locale="zh" group="INDICATOR_AUTO" param="ManualLaneChangeIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 手动变道转向灯（试验）

**菜单:** 车辆与硬件 \> 转向灯控制 \> 自动点亮

---

<!-- CARROT:SETTING:BEGIN ManualLaneChangeIndicator -->
<a id="ManualLaneChangeIndicator"></a>

## 手动变道转向灯（试验）

`ManualLaneChangeIndicator`

车速达到 5 km/h 且驾驶员转向靠近车道线时，仅亮灯。 右侧车道线到道路边缘至少需 2.5 米。 靠近中央线时也可能亮左转向灯。

<!-- CARROT:AUTO:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:AUTO:SOURCE facts="b67286a3435c03fbb62a53428a6c2de0e1bcf07206ada6742610a18a335f9c88" semantic="f91b1cd9cd447f87149cf31b1981a8323638db8d66ec03e2465214525366d8cb" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 车辆与硬件 \> 转向灯控制 \> 自动点亮
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ManualLaneChangeIndicator -->

<!-- CARROT:MANUAL:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:REVIEW reviewed-for="f91b1cd9cd447f87149cf31b1981a8323638db8d66ec03e2465214525366d8cb" reviewed-at="2026-12-18T03:23:26.102035+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

启用时根据驾驶员转向和边界接近请求转向灯。关闭仅停用此手动变道检测，手动转弯和ATC仍由各自设置控制。

手动向右变道时，系统检查右侧车道线到道路边缘的三处估算间距。任一处不足 2.5 米或无法确认时，不启动右转向灯。持续接近时会重新判断。此限制不影响已经亮起的灯或手动右转。仍要求车速至少5km/h、驾驶员意图、实际边界接近、有效车道宽度、连续性和近期目标线可信度，不请求自动转向。两秒内结束的接近请求后，独立确认的同向手动转弯可发出新请求；新的反向边界接近在双灯连续熄灭一秒后可重新确认。拨杆、反向灯、无效输入和取消仍优先，保留转向反馈隔离。靠近左侧中央线或右侧宽路肩时仍可能亮灯。即使有相邻车道，低估间距也可能延迟或阻止亮灯。
已有手动指示期间，若最近0.25秒内接近边界至0.5米以内，可等待最多0.25秒确认短暂回退。Panda/SPAS确认双侧车道同向重新分配后，沿用首次发送起至少两秒的保持，重新允许点灯的等待从确认跨线时计算。驾驶员反向转向、拨杆操作和无效输入仍立即取消。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END ManualLaneChangeIndicator -->

<!-- CARROT:SETTING:END ManualLaneChangeIndicator -->
