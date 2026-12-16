<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_RADAR" param="EnableRadarTracks" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 开启雷达轨迹 (0)

**菜单:** 车辆与硬件 \> 雷达

---

<!-- CARROT:SETTING:BEGIN EnableRadarTracks -->
<a id="EnableRadarTracks"></a>

## 开启雷达轨迹 (0)

`EnableRadarTracks`

-2: 仅视觉（测试） -1: 优先 SCC 0: 使用 SCC 距离和相对速度 1: 前雷达与视觉匹配 2: 模式 1 加低速 SCC 匹配 3: 前雷达匹配失败时使用 SCC 无可用数据时使用视觉。

<!-- CARROT:AUTO:BEGIN EnableRadarTracks -->
<!-- CARROT:AUTO:SOURCE facts="a6e8839889490a4b2e564385d3056cc713f73d1b2afdeacb7ae7185a271214f9" semantic="d8d1b0d4622399f5956a622c4458c4c7c80e0c672e5a7aaea17fa128dc2e0755" review="needs_review" -->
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
