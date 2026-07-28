<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_RADAR" param="CarrotRadarMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Carrot 雷达模式

**菜单:** 车辆与硬件 \> 雷达

---

<!-- CARROT:SETTING:BEGIN CarrotRadarMode -->
<a id="CarrotRadarMode"></a>

## Carrot 雷达模式

`CarrotRadarMode`

开启后，持续使用前雷达和角雷达跟踪车辆运动以检测切入车辆，并通过 Carrot Radar 新的摄像头与雷达信息匹配方式选择前车。对于既不支持角雷达也不支持雷达轨迹的车辆，其工作方式与现有模式相同。此设置会改变车辆的加减速行为，仅限在已验证的车辆上使用。

<!-- CARROT:AUTO:BEGIN CarrotRadarMode -->
<!-- CARROT:AUTO:SOURCE facts="dc1ed961c814c61d4733cb87c16c107c1e021a6d6cf2feb6dd84d5fbb658a5e0" semantic="236dbf1ea96c93fac5d00ef564dcd4cb9e019513dcaaae73b89ddf85c0585ebb" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 车辆与硬件 \> 雷达
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotRadarMode -->

<!-- CARROT:MANUAL:BEGIN CarrotRadarMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CarrotRadarMode -->

<!-- CARROT:SETTING:END CarrotRadarMode -->
