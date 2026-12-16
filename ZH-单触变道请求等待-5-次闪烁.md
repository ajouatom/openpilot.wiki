<!-- CARROT:GENERATED schema="1" locale="zh" group="INDICATOR_LEVER" param="LaneChangeLeverWait" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 单触变道请求等待 5 次闪烁

**菜单:** 车辆与硬件 \> 转向灯控制 \> 拨杆操作

---

<!-- CARROT:SETTING:BEGIN LaneChangeLeverWait -->
<a id="LaneChangeLeverWait"></a>

## 单触变道请求等待 5 次闪烁

`LaneChangeLeverWait`

轻拨后最多等待闪灯 5 次（约 4 秒）。变道条件仍不满足则取消。 仅适用于支持的现代 CAN-FD 车辆。

<!-- CARROT:AUTO:BEGIN LaneChangeLeverWait -->
<!-- CARROT:AUTO:SOURCE facts="21f5126ead99296fd3e09e1dc88d776b1c13b4db43c2f16ad9c6775f8ade7625" semantic="ae33831bc0e5141171b75224bf864786e7903e5addc1ddf98a8150add9c62d6d" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 车辆与硬件 \> 转向灯控制 \> 拨杆操作
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LaneChangeLeverWait -->

<!-- CARROT:MANUAL:BEGIN LaneChangeLeverWait -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END LaneChangeLeverWait -->

<!-- CARROT:SETTING:END LaneChangeLeverWait -->
