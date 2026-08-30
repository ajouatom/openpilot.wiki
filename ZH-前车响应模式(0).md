<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_LEAD" param="LeadResponseMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 前车响应模式(0)

**菜单:** 驾驶控制 \> 巡航与车距 \> 前车响应

---

<!-- CARROT:SETTING:BEGIN LeadResponseMode -->
<a id="LeadResponseMode"></a>

## 前车响应模式(0)

`LeadResponseMode`

0：平顺，利用余距提前轻柔响应；1：均衡；2：同步，更直接跟随前车加减速。安全余量不足时所有模式都会转为安全响应。

<!-- CARROT:AUTO:BEGIN LeadResponseMode -->
<!-- CARROT:AUTO:SOURCE facts="ce72a520c7e5d7860eeab33aef5dd80dea12ef89b8f1c98e649ab7c449cb4988" semantic="2431d5548070f4f4b76d0f06fecd4153db44c5999e21990fb6510aa0f5d532b0" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 平顺 (`0`)
- **范围:** 平顺 (`0`) ~ 同步跟随 (`2`)
- **步长:** `1`
- **选项:** `0` 平顺, `1` 均衡, `2` 同步跟随
- **菜单:** 驾驶控制 \> 巡航与车距 \> 前车响应
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadResponseMode -->

<!-- CARROT:MANUAL:BEGIN LeadResponseMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END LeadResponseMode -->

<!-- CARROT:SETTING:END LeadResponseMode -->
