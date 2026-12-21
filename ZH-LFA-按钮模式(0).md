<!-- CARROT:GENERATED schema="1" locale="zh" group="BUTTON_MODE" param="LfaButtonMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# LFA 按钮模式(0)

**菜单:** 驾驶控制 \> 按钮·预设 \> 按钮模式

---

<!-- CARROT:SETTING:BEGIN LfaButtonMode -->
<a id="LfaButtonMode"></a>

## LFA 按钮模式(0)

`LfaButtonMode`

0: 开关转向辅助 1: 减速停车后待命 2: 使用 LFA 控制 Carrot 巡航 短按并松开时，模式 0 开启 Carrot 巡航，模式 1、2 切换开关，模式 3 切换 Carrot 待命。模式 3 需单独开启普通巡航。 长按切换车道模式速度条件。

<!-- CARROT:AUTO:BEGIN LfaButtonMode -->
<!-- CARROT:AUTO:SOURCE facts="d5145a6de363685e6b78c36516d990609c90acca6f3fd30ea9312c09f197c66b" semantic="1ec718c9319bd036a161d67b63e469fe930c82efd3bd025358a5decc94b2f9ba" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `0`
- **范围:** `0` ~ `2`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 按钮·预设 \> 按钮模式
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LfaButtonMode -->

<!-- CARROT:MANUAL:BEGIN LfaButtonMode -->
<!-- CARROT:REVIEW reviewed-for="1ec718c9319bd036a161d67b63e469fe930c82efd3bd025358a5decc94b2f9ba" reviewed-at="2026-12-21T01:09:40+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

短按时，0 切换转向辅助，1 启用减速停车待命，2 使用 LFA 控制 Carrot 巡航。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

选择 2 后，短按在巡航模式 0 下开启 Carrot 巡航，在模式 1、2 下切换开关，在模式 3 下切换待命。灰色 **Carrot** 表示已识别按键，普通巡航需单独开启。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

长按切换车道模式速度条件。若短按后没有标记，请检查保持提示并确认车辆支持 LFA 按钮信号。
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END LfaButtonMode -->

<!-- CARROT:SETTING:END LfaButtonMode -->
