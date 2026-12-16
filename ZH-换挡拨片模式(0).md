<!-- CARROT:GENERATED schema="1" locale="zh" group="BUTTON_MODE" param="PaddleMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 换挡拨片模式(0)

**菜单:** 驾驶控制 \> 按钮·预设 \> 按钮模式

---

<!-- CARROT:SETTING:BEGIN PaddleMode -->
<a id="PaddleMode"></a>

## 换挡拨片模式(0)

`PaddleMode`

0: 开启巡航 1: 巡航待命 2: 自动减速 3: Carrot 巡航

<!-- CARROT:AUTO:BEGIN PaddleMode -->
<!-- CARROT:AUTO:SOURCE facts="02f01f0108a6984d52637abcb8973c74b5a1acb9949fe79e22ad536052dc24ed" semantic="20e3fa0c8147c4451e52559a3be006ce6f0cd092d62a3520680ca63ce6a893f7" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `1`
- **范围:** `0` ~ `3`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 按钮·预设 \> 按钮模式
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END PaddleMode -->

<!-- CARROT:MANUAL:BEGIN PaddleMode -->
<!-- CARROT:REVIEW reviewed-for="513264e6a1d57186ce13925ba169f9b25c61b0d5d02385d078e00fd84cb40d9d" reviewed-at="2026-11-16T08:00:00+09:00" -->

<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

拨片模式2将停车交给信号灯停车或接近静止前车后, 停车时恢复原设定速度。停车请求消失超过1秒时也恢复。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END PaddleMode -->

<!-- CARROT:SETTING:END PaddleMode -->
