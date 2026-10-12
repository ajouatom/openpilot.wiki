<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_TRAFFIC" param="SignalAssistMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 信号辅助模式（试验）

**菜单:** 驾驶控制 \> 速度与减速 \> 信号灯

---

<!-- CARROT:SETTING:BEGIN SignalAssistMode -->
<a id="SignalAssistMode"></a>

## 信号辅助模式（试验）

`SignalAssistMode`

0:关闭辅助。1:识别、显示、提醒及停车时红灯起步限制。2:在1的基础上增加减速准备；无前车且确认有效红灯时逐渐请求约-0.5m/s²减速。修改约1秒内生效，观察进程重启可能更久。与主模型检测独立，试验功能仍可能误检或漏检。

<!-- CARROT:AUTO:BEGIN SignalAssistMode -->
<!-- CARROT:AUTO:SOURCE facts="b130c0ea9b3fca74d29583455cc9ffe26538e57be8cc474e8399f93f5fa7adf1" semantic="bbe18a6c19840473a81e3aee6137acfb15029f4377994903ddef0cb9f16071c0" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `0`
- **范围:** `0` ~ `2`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 速度与减速 \> 信号灯
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END SignalAssistMode -->

<!-- CARROT:MANUAL:BEGIN SignalAssistMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END SignalAssistMode -->

<!-- CARROT:SETTING:END SignalAssistMode -->
