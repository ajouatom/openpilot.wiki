<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_GAP" param="EnableSpeedTF" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 开启基于速度的跟车时间 (0)

**菜单:** 驾驶控制 \> 巡航与车距 \> 车距

---

<!-- CARROT:SETTING:BEGIN EnableSpeedTF -->
<a id="EnableSpeedTF"></a>

## 开启基于速度的跟车时间 (0)

`EnableSpeedTF`

-1: 0/30/60/90km/h 分段 -2: 0/40/80/120km/h 分段 -3: 0/50/100/150km/h 分段 1~50%: 100km/h 以下减小跟车时间

<!-- CARROT:AUTO:BEGIN EnableSpeedTF -->
<!-- CARROT:AUTO:SOURCE facts="b0a15e520d1cd3c38b908c704735fc3d5204c1b596f11f5e56056ebc87bf7ae4" semantic="936afeb6e20410a85a46cb8123acf46ac36cd72c93952ac44c98fa4387392713" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `0`
- **范围:** `-3` ~ `50`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 巡航与车距 \> 车距
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END EnableSpeedTF -->

<!-- CARROT:MANUAL:BEGIN EnableSpeedTF -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END EnableSpeedTF -->

<!-- CARROT:SETTING:END EnableSpeedTF -->
