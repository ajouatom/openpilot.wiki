<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_LIMIT" param="AutoRoadSpeedLimitOffset" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 道路限速偏移 (-1)

**菜单:** 驾驶控制 \> 速度与减速 \> 限速

---

<!-- CARROT:SETTING:BEGIN AutoRoadSpeedLimitOffset -->
<a id="AutoRoadSpeedLimitOffset"></a>

## 道路限速偏移 (-1)

`AutoRoadSpeedLimitOffset`

道路限速 + 设定值, -1: 不使用

<!-- CARROT:AUTO:BEGIN AutoRoadSpeedLimitOffset -->
<!-- CARROT:AUTO:SOURCE facts="e549c6a5202fbf2d640170cf0a84443e9a53da6bf9b609706ffc6ed004a83c02" semantic="4e35d5a4d2ce2702b10b336d7e982781e60ea48724b8f97f29540fa36a14137d" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `-1km/h`
- **范围:** `-1km/h` ~ `100km/h`
- **步长:** `1`
- **显示单位:** `km/h`
- **菜单:** 驾驶控制 \> 速度与减速 \> 限速
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoRoadSpeedLimitOffset -->

<!-- CARROT:MANUAL:BEGIN AutoRoadSpeedLimitOffset -->
<!-- CARROT:REVIEW reviewed-for="" -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

关闭公制后，网页显示、数字输入和+/−使用mph。输入按原有存储精度取整后重新显示；说明中的示例仍按其明确标出的单位理解，不迁移现有保存值或配置文件。
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoRoadSpeedLimitOffset -->

<!-- CARROT:SETTING:END AutoRoadSpeedLimitOffset -->
