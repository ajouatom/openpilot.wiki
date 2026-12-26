<!-- CARROT:GENERATED schema="1" locale="zh" group="DISP_BRIGHT" param="CarrotUiRenderer" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 行车图形(1)

**菜单:** 显示 \> 亮度与视图

---

<!-- CARROT:SETTING:BEGIN CarrotUiRenderer -->
<a id="CarrotUiRenderer"></a>

## 行车图形(1)

`CarrotUiRenderer`

选择行车画面。 0: 经典（恢复用） 1: 现代（默认） 重启后生效。现代版无法启动时回到经典版。

<!-- CARROT:AUTO:BEGIN CarrotUiRenderer -->
<!-- CARROT:AUTO:SOURCE facts="62f38545a5d84b111fdcf2b5a877748519fe1c786b70dca582ce2044665cec2c" semantic="8558d7cb9faf9d8c8d6e9d7ca9111a077df87149d2d886ed0fbedb705db61056" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 1 现代 (`1`)
- **范围:** 0 经典 (`0`) ~ 1 现代 (`1`)
- **步长:** `1`
- **选项:** `0` 0 经典, `1` 1 现代
- **菜单:** 显示 \> 亮度与视图
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotUiRenderer -->

<!-- CARROT:MANUAL:BEGIN CarrotUiRenderer -->
<!-- CARROT:REVIEW reviewed-for="8558d7cb9faf9d8c8d6e9d7ca9111a077df87149d2d886ed0fbedb705db61056" reviewed-at="2026-12-26T07:55:10Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

`0` 保留原有行车画面。`1` 使用现代版，重新布置车速、前车距离、车道、转向提示和警告。主页和设置不变。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

停车后保存并重启。检查画面、警告和触控响应。要恢复经典版，请保存 `0` 并重启。 首次启动包含此变更的版本时，网页和行车画面会一次性切换至现代版。后续更新会分别保留已保存的选择。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

无法启动时会恢复经典画面。网页界面单独选择。
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CarrotUiRenderer -->

<!-- CARROT:SETTING:END CarrotUiRenderer -->
