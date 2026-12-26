<!-- CARROT:GENERATED schema="1" locale="zh" group="DISP_BRIGHT" param="CarrotUiRenderer" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 行车图形(0)

**菜单:** 显示 \> 亮度与视图

---

<!-- CARROT:SETTING:BEGIN CarrotUiRenderer -->
<a id="CarrotUiRenderer"></a>

## 行车图形(0)

`CarrotUiRenderer`

0: 经典（默认） 1: 现代（实验） 重启后生效。现代版无法启动时回到经典版。

<!-- CARROT:AUTO:BEGIN CarrotUiRenderer -->
<!-- CARROT:AUTO:SOURCE facts="ef1cea60646f5f0fc574b427f599599095090c18e0b78177390b011ad22fe7cb" semantic="ac1a6324f1da8bf95fe5a2640caf61d06fa94a4e2e5a65a3721b3ed2bfa4f743" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 0 经典 (`0`)
- **范围:** 0 经典 (`0`) ~ 1 现代 (`1`)
- **步长:** `1`
- **选项:** `0` 0 经典, `1` 1 现代
- **菜单:** 显示 \> 亮度与视图
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotUiRenderer -->

<!-- CARROT:MANUAL:BEGIN CarrotUiRenderer -->
<!-- CARROT:REVIEW reviewed-for="ac1a6324f1da8bf95fe5a2640caf61d06fa94a4e2e5a65a3721b3ed2bfa4f743" reviewed-at="2026-12-26T05:51:12Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

`0` 保留原有行车画面。`1` 使用现代版，重新布置车速、前车距离、车道、转向提示和警告。主页和设置不变。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

停车后保存并重启。检查画面、警告和触控响应。要恢复经典版，请保存 `0` 并重启。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

现代版是实验功能。无法启动时会恢复经典画面。网页界面单独选择。
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CarrotUiRenderer -->

<!-- CARROT:SETTING:END CarrotUiRenderer -->
