<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_TRAFFIC" param="SignalAssistMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 信号辅助模式（试验）

**菜单:** 驾驶控制 \> 速度与减速 \> 信号灯

---

<!-- CARROT:SETTING:BEGIN SignalAssistMode -->
<a id="SignalAssistMode"></a>

## 信号辅助模式（试验）

`SignalAssistMode`

0:关闭辅助。1:识别、显示、提醒及停车时红灯起步限制。2:在1的基础上增加减速准备；无前车且确认有效红灯时逐渐请求约-0.5m/s²减速。夜间需要至少两个同向红灯和道路范围支持，不生成停车距离。红灯证据消失或与绿灯冲突时解除准备减速。修改约1秒内生效，观察进程重启可能更久。与主模型检测独立，试验功能仍可能误检或漏检。

<!-- CARROT:AUTO:BEGIN SignalAssistMode -->
<!-- CARROT:AUTO:SOURCE facts="60c0d6ef838c9dc50d557c92a6816589aed538fbdb4bc681105666f0eb566f47" semantic="fbcb1c3cd7ab45645c0510d2c7f8b4a872d317dfdf2e1a347f5b64de5a9a3439" review="needs_review" -->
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
