<!-- CARROT:GENERATED schema="1" locale="zh" group="DISP_BRIGHT" param="ShowModelView" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 行车画面布局(C4)

**菜单:** 显示 \> 亮度与视图

---

<!-- CARROT:SETTING:BEGIN ShowModelView -->
<a id="ShowModelView"></a>

## 行车画面布局(C4)

`ShowModelView`

隐藏摄像头和路径后仍显示车速和警告。 连接外接 HUD 时，优先使用对应的本机摄像头设置。

<!-- CARROT:AUTO:BEGIN ShowModelView -->
<!-- CARROT:AUTO:SOURCE facts="7682899b39e76655451faea0e35faa59bd3f5390c563a6350a0af82a42bcb837" semantic="5d0063eeb9b8ab9cea6fe73e30a6570b6ee1cdb82d23babd6f5affdf05b96c13" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 0 摄像头 + 车道线/路径 (`0`)
- **范围:** 0 摄像头 + 车道线/路径 (`0`) ~ 3 隐藏两者 (`3`)
- **步长:** `1`
- **选项:** `0` 0 摄像头 + 车道线/路径, `1` 1 仅摄像头, `2` 2 仅车道线/路径, `3` 3 隐藏两者
- **菜单:** 显示 \> 亮度与视图
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ShowModelView -->

<!-- CARROT:MANUAL:BEGIN ShowModelView -->
<!-- CARROT:REVIEW reviewed-for="c8040075196baa91f6b37ffa483d6e1197e44f8bd97dd6bfca9c50ab762b41de" reviewed-at="2026-10-08T09:28:59.208385+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 动作

选择 C4 行车画面的视频和图形。车道线/路径图形包含前车标记。

- `0` — 在摄像头视频上显示车道线/路径。
- `1` — 仅显示摄像头视频。
- `2` — 在黑色背景上显示车道线/路径。
- `3` — 隐藏视频和车道线/路径，速度、警告和驾驶员状态仍会显示。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

不受亮度设置影响，进入行车模式后无需额外等待。行车中更改后约五秒内生效，无需重启。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

不适用于 C3/C3X。连接外部 HUD 且 `ShowCameraWithCluster=0` 时，无论此处如何选择，本机摄像头视频和车道线/路径都会隐藏。

不改变摄像头拍摄、驾驶判断或车辆控制。
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END ShowModelView -->

<!-- CARROT:SETTING:END ShowModelView -->
