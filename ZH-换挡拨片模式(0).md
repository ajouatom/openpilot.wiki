<!-- CARROT:GENERATED schema="1" locale="zh" group="BUTTON_MODE" param="PaddleMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 换挡拨片模式(0)

**菜单:** 驾驶控制 \> 按钮·预设 \> 按钮模式

---

<!-- CARROT:SETTING:BEGIN PaddleMode -->
<a id="PaddleMode"></a>

## 换挡拨片模式(0)

`PaddleMode`

动能回收拨片后, 0: 巡航开启, 1: 巡航就绪, 2: 减速并巡航就绪, 3: 胡萝卜巡航

<!-- CARROT:AUTO:BEGIN PaddleMode -->
<!-- CARROT:AUTO:SOURCE facts="b31ed84fc8b3b57ee25e2f804a8192fc676c03d9f81a210f69c68bb48999d657" semantic="513264e6a1d57186ce13925ba169f9b25c61b0d5d02385d078e00fd84cb40d9d" review="current" -->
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
