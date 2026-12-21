<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_TRAFFIC" param="SignalAssistMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 信号辅助模式（试验）

**菜单:** 驾驶控制 \> 速度与减速 \> 信号灯

---

<!-- CARROT:SETTING:BEGIN SignalAssistMode -->
<a id="SignalAssistMode"></a>

## 信号辅助模式（试验）

`SignalAssistMode`

0: 关闭 1: 显示、提醒和停车时红灯限制起步 2: 模式 1 加行驶中红灯预减速 comma 3 和 3X（1928×1208）的模式 1 和 2 均仅显示信号灯颜色。 可能误检或漏检，仅靠辅助减速无法停车。

<!-- CARROT:AUTO:BEGIN SignalAssistMode -->
<!-- CARROT:AUTO:SOURCE facts="3b3f655aa1ae5e8a7c91f8442c3794ab0471f657a9124355a74463e1c00d4ed3" semantic="6bb04759f9ab8af0036b1b38d9bcafc7f8e1886adf8fa7664707bfd6420e5985" review="needs_review" -->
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
