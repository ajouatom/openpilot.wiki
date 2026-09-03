<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_RADAR" param="EnableRadarTracks" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 开启雷达轨迹 (0)

**菜单:** 车辆与硬件 \> 雷达

---

<!-- CARROT:SETTING:BEGIN EnableRadarTracks -->
<a id="EnableRadarTracks"></a>

## 开启雷达轨迹 (0)

`EnableRadarTracks`

-2: VOACC 纯视觉测试 -1: 无视觉匹配始终使用 SCC；无 SCC 时使用视觉 0: SCC 与视觉匹配；失败时使用视觉 1: 仅前雷达与视觉匹配；失败时使用视觉 2: 前雷达 + 低速 SCC 与视觉匹配；失败时使用视觉 3: 前雷达视觉匹配失败后始终使用 SCC；无 SCC 时使用视觉 新视觉目标要求 prob \>= 0.40；强制 SCC 忽略横向位置

<!-- CARROT:AUTO:BEGIN EnableRadarTracks -->
<!-- CARROT:AUTO:SOURCE facts="a2c7ff6752b160c6c62254234e1fab12a59a3dc282b9ae222b8503991109d864" semantic="431569381a0ad40e958fc8b995d1da920b0da93c10d611d9748a596ff1453796" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** `0`
- **范围:** `-2` ~ `3`
- **步长:** `1`
- **菜单:** 车辆与硬件 \> 雷达
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END EnableRadarTracks -->

<!-- CARROT:MANUAL:BEGIN EnableRadarTracks -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END EnableRadarTracks -->

<!-- CARROT:SETTING:END EnableRadarTracks -->
